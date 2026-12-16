# Part 3. The browser flow, and the four ways it bites you

[Back to the series](README.md)

The reason this control is quoted as a project is that the failure modes are
real. Four of them produce no error message. That is worth an afternoon of
care, not a procurement.

This part is the afternoon. Every warning below describes something that fails
silently, and every one of them has a two-line fix.

## What this part achieves

At the end of this part your realm has a working browser flow that requires a
passkey from anyone who holds one, you are enrolled, and you have proven a
phishing-resistant login against a real account. Users who hold no passkey are
unaffected and keep whatever second factor they had.

This is the part where a wrong move locks everyone out of the realm, including
you.

## Prerequisites

Part 2 complete. The policy set, the relying party identifier confirmed against
your browser's address bar, the passwordless enrollment action disabled.

Have a second administrative session open in a different browser, logged in,
before you bind anything. If a bind goes wrong, that open session is how you
undo it.

## The structure you are building

```
Browser flow
├── cookie                              ALTERNATIVE
└── forms subflow                       ALTERNATIVE
    ├── username/password form          REQUIRED
    ├── conditional WebAuthn subflow    CONDITIONAL
    │   ├── condition: user configured  REQUIRED
    │   └── WebAuthn authenticator      REQUIRED
    └── conditional OTP subflow         CONDITIONAL
        ├── condition: user configured  REQUIRED
        └── OTP form                    REQUIRED
```

CONDITIONAL on the subflow, REQUIRED on the factor inside it. That combination
means: if the gate matches you, the factor is mandatory, with no alternative
sibling to fall through to.

Build it node by node. Do not copy the built-in browser flow and edit it. A copy
inherits automatically generated subflow aliases that differ between Keycloak
versions, so every subsequent step becomes a guess at names you did not choose.
Building it means every alias is yours and the result is reproducible on the
next realm.

## Why the WebAuthn branch is CONDITIONAL and not REQUIRED

This is the single most important sentence in the series.

A REQUIRED WebAuthn execution fails authentication for any user who holds no
passkey. Keycloak evaluates required actions, which is where the enrollment
prompt lives, only after the authentication flow has already succeeded. So the
enrollment action never gets a chance to run. There is no path by which a user
without a passkey can obtain one.

The result is that every existing user is locked out permanently. Including
every administrator. Including the one who would undo the change.

CONDITIONAL with a "condition: user configured" gate produces the posture you
actually want. A user who holds a passkey must present it, with no alternative
branch to fall through to. A user who does not falls past the branch and is
prompted to enroll once the action is assigned in part 4. Once everyone is enrolled the security posture is identical
to a bare REQUIRED, without the lockout.

## Why the OTP branch is there

Binding a custom browser flow replaces the built-in one. The built-in flow ships
a conditional OTP subflow.

A custom flow with no OTP execution therefore does not merely fail to add
phishing resistance. It removes the existing second factor from every user who
holds a one-time password and no passkey. On the day you bind, that is your
entire user base. You would take the organization from password plus OTP down to
password alone, and fail 3.5.3 outright, while believing you had just
strengthened authentication.

Carry both branches. A user with a passkey is challenged for it. A user with
only OTP is still challenged for OTP. A user with both is challenged for both.
The OTP branch is retired deliberately in part 5, never as a side effect of
binding.

## Step 1. Create the flow and its nodes

Create a top-level flow of type basic-flow with an alias you choose and record.
Then add, in order:

1. `auth-cookie` at the top level, requirement ALTERNATIVE. This lets an existing
   session short-circuit the flow.
2. A subflow for the forms, requirement ALTERNATIVE.
3. Inside the forms subflow: `auth-username-password-form`, requirement REQUIRED.
4. Inside the forms subflow: a subflow for the conditional WebAuthn branch,
   requirement CONDITIONAL.
5. Inside the forms subflow: a subflow for the conditional OTP branch,
   requirement CONDITIONAL.
6. Inside the WebAuthn subflow: `conditional-user-configured` REQUIRED, then
   `webauthn-authenticator` REQUIRED.
7. Inside the OTP subflow: `conditional-user-configured` REQUIRED, then
   `auth-otp-form` REQUIRED.

Note that `conditional-user-configured` appears twice, once in each branch. That
is correct, and it is also the source of the second failure below.

## Two failure modes in the build itself

**Adding an execution twice produces no error.** The API call that adds an
execution to a flow does not reject a duplicate. It silently appends a second
one. A flow carrying two WebAuthn executions prompts the user for their passkey
twice in a single login. If you are scripting this, check whether an execution
is already present before adding it. If you are clicking through the console, do
not click twice when a page is slow.

**Scope every change to the subflow you mean.** Because
`conditional-user-configured` exists in both branches, any operation that
searches a flattened view of the whole flow finds the first instance and stops.
The second gate then never gets added, or stays at its default state, which is
disabled. A conditional subflow whose condition is disabled is not conditional at
all. It either applies to everyone or to no one, depending on version, and
neither is what you want. Address each subflow by its own alias.

The symptom of this one is misleading. The OTP branch runs for users it should
not, or fails to run for users it should, while the WebAuthn branch behaves
correctly. It looks like an OTP problem. It is a scoping problem.

## Step 2. Bind the flow

Set the flow you built as the realm's browser flow.

Binding is safe at this point in both an enforced and an opt-in rollout, because
the conditional branches mean nobody's experience changes until they hold a
credential. A user with no passkey and no OTP sees a password prompt, exactly as
before.

## Step 3. Enroll yourself, alone

Trigger the `webauthn-register` required action on your own account only. Log
out, log in, and complete the enrollment when prompted.

Enroll two authenticators, not one. The
`webAuthnPolicyAvoidSameAuthenticatorRegister` setting from part 2 prevents you
registering the same one twice, so the second has to be genuinely separate. This
is the difference between a lost laptop being an inconvenience and a lost laptop
being a recovery incident.

Doing this alone, before part 4, means any mistake affects exactly one account.

## How to verify this part

1. **The positive test.** Log in as yourself. Confirm the passkey is requested
   after the password, and that the browser prompts for a biometric or a PIN. If
   there is no biometric or PIN prompt, user verification is not set to
   `required` and you do not have two factors.
2. **The lockout test.** This is the one people skip. Add `webauthn-register`
   to the required actions of a test account that holds no passkey, then log in
   as that account. It must succeed and it must prompt for enrollment. If it
   fails, your WebAuthn branch is REQUIRED rather than CONDITIONAL and you are
   one enforcement run away from locking out the organization.
3. **The regression test.** Log in as a test account that holds an OTP
   credential and no passkey. It must still be challenged for the one-time password. If it
   is not, your OTP branch is missing or ungated and you have quietly removed
   MFA.
4. **The read-back.** Confirm the realm's bound browser flow is the alias you
   created, and that the relying party identifier is still your public name.

Do not proceed to part 4 until tests 2 and 3 both pass. They are the two failure
modes that cannot be detected by using the system normally.

## Which assessment objectives this part satisfies

You can now demonstrate a phishing-resistant authentication ceremony against a
live account. For CMMC practice IA.L2-3.5.3, this part begins to support two
objectives, for the account you enrolled:

| Objective | Requirement text | Artifact from this part |
|---|---|---|
| [b] | multifactor authentication is implemented for local access to privileged accounts | The realm read-back from verification step 4, showing the bound flow, relying party identifier, user verification setting and signature algorithm, paired with your list of privileged accounts |
| [c] | multifactor authentication is implemented for network access to privileged accounts | The same read-back, plus an authentication event log entry for your own login showing the WebAuthn authenticator executing |

Capture both artifacts now, while you know what you just did.

Objective [d], network access for non-privileged accounts, is not supported yet.
You have enrolled nobody else. Part 4 does that.

Objective [a], that privileged accounts are identified, is not satisfied by any
configuration. It is a document you write.

Requirement 3.5.4, replay-resistant authentication, is satisfied by the same
configuration. The WebAuthn ceremony signs a server-issued challenge that is
valid once, so a captured authenticator output cannot be reused.

Part 4 enrolls everyone else. Deploy it.

## Sources for this part

| Claim | Where to check it |
|---|---|
| 3.5.3 and 3.5.4 requirement text | [NIST SP 800-171 Rev 2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-171r2.pdf), section 3.5 |
| Assessment objectives [a] through [d] | [CMMC Assessment Guide Level 2](https://dowcio.war.gov/Portals/0/Documents/CMMC/AssessmentGuideL2v2.pdf), IA.L2-3.5.3 |
| Phishing resistance definition and verifier name binding | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), section 3.2.5 |
| Relying party identifier and credential scoping to origins | [W3C Web Authentication](https://www.w3.org/TR/webauthn-2/), sections 1 and 4 |
| Flow structure, execution identifiers and every failure mode above | Working implementation against Keycloak 26.5.4, upstream distribution |

---

Previous: [Part 2](02-webauthn-policy.md)  
Next: [Part 4](04-enrollment.md)
