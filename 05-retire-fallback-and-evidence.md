# Part 5. Retiring the fallback, and the evidence pack

[Back to the series](README.md)

The last step is the one people expect to be hardest, and it is a handful of
settings. The work that got you here was an afternoon plus the time your users
took to enroll.

What makes this part dangerous is not difficulty. It is order. Do these steps
before the gate from part 4 returns empty and you will remove authentication from
real accounts rather than strengthen it.

## What this part achieves

At the end of this part the phishable fallback factor is gone, session lifetimes
meet AAL2, and you hold an evidence pack that maps to each assessment objective
in the family.

## Prerequisites

The gate query from part 4 returns empty for this realm. Not nearly empty.
Empty.

## Why the order matters

Retiring the fallback while anyone lacks a passkey does not weaken their
authentication. It removes it. That user holds no passkey, has no OTP branch to
fall into, and, if it was excluded from enrollment in part 4, receives no
enrollment prompt, because the prompt fires after
authentication succeeds and their authentication now has nothing to succeed with.
They log in with a password alone, or not at all.

Three conditions must all hold before you disable anything:

1. The realm is in enforced mode, meaning step 2 of part 4 actually ran against
   existing users.
2. The gate query returns empty.
3. Every account you excluded from enrollment, other than service accounts and
   disabled accounts, has a compensating phishing-resistant path.

The third catches people. Any account you excluded from enrollment reaches this
point holding no passkey, receiving no prompt, and about to lose its OTP branch.
If an account genuinely requires an exemption, give it a compensating
phishing-resistant path, a certificate under channel binding for instance,
before you continue.

Run the gate query immediately before making changes, not from memory of last
week's run. If you are scripting this, run the check before anything mutates. The
disable happens earlier in a run than the enrollment logic, so a check that fails
halfway leaves the realm with OTP already off.

## Step 1. Disable the OTP branch

Set the conditional OTP subflow's requirement to DISABLED.

Disable it rather than deleting it. A disabled branch can be re-enabled in
seconds if something surprising happens. A deleted one has to be rebuilt
correctly under pressure.

## Step 2. Disable the OTP enrollment prompt

Set the `CONFIGURE_TOTP` required action to disabled, with default action false.

With the branch disabled, one-time passwords no longer participate in browser
login at all. This step stops Keycloak prompting users to enroll a factor that
nothing consumes.

## Step 3. Leave existing credentials alone

Do not bulk-delete users' existing one-time password credentials.

They are inert once the branch is disabled. Deleting credentials is an action
against real people's accounts, and it is not something a configuration change
should do quietly. If you want them gone, remove them deliberately, as a separate
decision, with a record.

## Step 4. Set session lifetimes

Authenticator strength is only half of AAL2. Section 2.2.3 of NIST SP 800-63B-4
states that the reauthentication overall timeout SHOULD be no more than 24 hours
and the inactivity timeout SHOULD be no more than 1 hour.

Set the realm's idle and maximum session lifetimes within those bounds. Confirm
they apply to the realms your users actually reach, rather than only to the
administrative realm.

This is the most commonly skipped requirement in the family, and it is trivially
checkable by anyone who thinks to check.

Note the revision. SP 800-63B changed these numbers between Rev 3 and Rev 4.
Cite the revision you configured against.

## Step 5. Write down the recovery process

A user will lose the device holding their passkey. Decide now what happens, and
do not make it a one-time password.

A phishable recovery path defeats the entire control, because an attacker will
simply use the recovery path instead of the front door. The process that works:
verify the human out of band, delete the dead credential, and set a time-boxed
enrollment action so they register a new one at next login.

Enrolling two authenticators per user at onboarding, as in part 3, means this
happens rarely.

## Two things a realm configuration does not cover

Both are commonly missed. Both are worth checking before you call this finished.

**Your administrative realm.** If it was excluded from the rollout, the usual
compensating control is network isolation, meaning the admin console is
not reachable from the internet. That is a legitimate position, but it has to be
evidenced with firewall rules and a network diagram rather than asserted. An
assessor will test the admin console path.

**Direct grant.** A password grant issued against a client with direct access
grants enabled returns a token with no second factor, bypassing the browser flow
this entire series just built. Audit which clients have that flag set before
disabling it, because integrations may depend on it. Do not leave it unexamined.

## How to verify this part

1. Log in as a user who previously used a one-time password. Confirm the passkey
   is requested and the OTP prompt does not appear.
2. Confirm no user is prompted to enroll a one-time password.
3. Confirm session idle and maximum lifetimes are within the AAL2 bounds on a
   user-facing realm.
4. Re-run the gate query. Confirm it still returns empty.
5. Attempt a direct grant against one of your clients. If it returns a token and
   that client does not need direct grant, disable direct access grants on that
   client and test again. Confirm it no longer returns a token.

## Which assessment objectives this part satisfies

CMMC practice IA.L2-3.5.3 carries four assessment objectives. Assemble one
artifact for each.

| Objective | Requirement text | Artifact |
|---|---|---|
| [a] | privileged accounts are identified | The document you wrote in part 4 listing which accounts are privileged and why. Not a system export |
| [b] | multifactor authentication is implemented for local access to privileged accounts | Realm configuration read-back showing the bound flow, relying party identifier, user verification requirement and signature algorithm, paired with the account list from [a] |
| [c] | multifactor authentication is implemented for network access to privileged accounts | The same read-back, plus an authentication event log entry showing the WebAuthn authenticator executing for a privileged account |
| [d] | multifactor authentication is implemented for network access to non-privileged accounts | The same read-back for the user-facing realm, plus the gate query output from part 4 on the day it first returned empty |

Requirement 3.5.4, replay-resistant authentication, is satisfied by the same
configuration and needs one sentence. The WebAuthn ceremony signs a
server-issued challenge that is valid once, so a captured authenticator output
cannot be reused.

## The read-back, and what belongs in it

Finish by reading the realm back through the administration REST API and
recording:

- the bound browser flow
- the relying party identifier
- the user verification setting
- the signature algorithms
- whether the OTP branch is live
- whether enrollment is enforced or opt-in (enforced means step 2 of part 4 ran
  against existing users)

A read-back holds configuration only and never credential material, so it is
safe to log and safe to hand over.

## On the form of the evidence

Capture configuration read-backs, not screenshots.

A read-back is machine-generated, timestamped, complete, and reproducible on
demand. A screenshot shows one page of a console at one moment, proves nothing
about the rest of the configuration, and becomes stale the day someone changes a
setting.

Run it on a schedule, not once. The question an assessor is asking is not whether
you configured this last year. It is whether it is configured now.

That is the series. The control is deployed, the fallback is retired, and the
evidence exists. Deploy it on your next realm the same way.

## Sources for this part

| Claim | Where to check it |
|---|---|
| 3.5.3 and 3.5.4 requirement text | [NIST SP 800-171 Rev 2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-171r2.pdf), section 3.5 |
| Assessment objectives [a] through [d] | [CMMC Assessment Guide Level 2](https://dowcio.war.gov/Portals/0/Documents/CMMC/AssessmentGuideL2v2.pdf), IA.L2-3.5.3 |
| AAL2 session timeouts, inactivity and reauthentication | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), section 2.2.3 |
| Phishing resistance definition and channel binding | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), section 3.2.5 |
| Flow and required action behavior, direct grant bypass | Working implementation against Keycloak 26.5.4, upstream distribution |

---

Previous: [Part 4](04-enrollment.md)
