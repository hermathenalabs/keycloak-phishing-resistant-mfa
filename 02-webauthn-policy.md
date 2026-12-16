# Part 2. A WebAuthn policy, with FIPS intact

[Back to the series](README.md)

The version of this control people are quoted involves hardware for every user
and a project to roll it out. The version in this part is a set of values on a
realm you already run.

It is an afternoon. Part 1 established why the control is worth setting.
This part sets it.

## What this part achieves

At the end of this part your realm has a WebAuthn policy configured with values
that satisfy AAL2, and you have confirmed it did not disturb a FIPS-enabled
crypto posture.

No authentication behavior changes yet. Nothing you do here can lock anyone out.
That is deliberate. The policy is set before the flow that consumes it exists.

## Prerequisites

Confirm all five before making any change.

1. **Keycloak 26.x, version recorded.** Note the exact version. Flow internals
   differ between major versions and your evidence should say what you ran.
2. **A public DNS name your users' browsers actually reach, with a certificate
   that the browser trusts.** WebAuthn requires a secure context. It will not
   operate over plain HTTP, and it will not operate against a name the browser
   does not trust.
3. **Administrative access** to the admin console or the administration REST
   API.
4. **Two separate authenticators** for your own enrollment in part 3. One can be
   the platform authenticator on your laptop, such as Windows Hello or Touch ID.
   The second must be a different one, such as the passkey on your phone or a
   hardware key.
5. **A written decision on scope:** which realms are in this rollout. Write it
   down now. It determines the enforcement decisions in part 4.

This has been carried out on Rocky Linux 9 under a STIG baseline and on Ubuntu
Pro, both with FIPS enabled. Installing Keycloak on either is documented
upstream and is not reproduced here. Nothing in the configuration below is
specific to either platform.

Keycloak upstream is Apache 2.0 and WebAuthn is core, not a paid tier. The cost
is configuration and rollout, not licensing.

The field names used throughout this part are administration REST API field
names. They are exact for Keycloak 26.5.4. The admin console exposes the
same policy under its own labels, which are not reproduced here.

## Step 1. Establish the relying party identifier

Do this first. Every other value is inert if this one is wrong.

The relying party identifier must be the public fully qualified domain name that
your users' browsers reach, or a registrable parent of it. It is not the
internal hostname of the server running Keycloak.

If your users arrive through a reverse proxy, the value is the proxy's public
name. That is what appears in the address bar. The internal hostname never does.

Getting this wrong does not produce a helpful error. Registration and
authentication ceremonies fail in the browser with a message that tells the user
nothing and the administrator less. Determine the value before you continue, and
write it into your build notes.

## Step 2. Set the WebAuthn policy

Keycloak maintains two independent WebAuthn policy blocks. One governs WebAuthn
used as a second factor after a password. The other governs passwordless, where
the passkey is the entire login. They are consumed by different authenticator
providers and different enrollment actions.

Configure both. Bind only the two-factor one, in part 3. Configuring both now
means a later move to passwordless is a change of which flow is bound rather
than a rebuild.

| Set | To | Why |
|---|---|---|
| `webAuthnPolicyRpEntityName` | Your organization name | Displayed in the browser and operating system passkey prompt. Users see it |
| `webAuthnPolicyRpId` | The public FQDN from step 1 | The control itself. See part 1 |
| `webAuthnPolicySignatureAlgorithms` | `ES256` | See step 3 |
| `webAuthnPolicyUserVerificationRequirement` | `required` | Forces the authenticator to verify the human by biometric or PIN. This is what makes a passkey two factors on its own, possession plus verification, and it is what carries AAL2. Do not set this to `preferred` |
| `webAuthnPolicyAttestationConveyancePreference` | `none` | Synced passkeys cannot produce meaningful attestation. Requiring it excludes the enrollment path the standard already accepts, for no gain |
| `webAuthnPolicyAuthenticatorAttachment` | not specified | Permits both platform authenticators and hardware keys. Staff use what is already on their laptop. Anyone who wants a hardware key can still use one |
| `webAuthnPolicyRequireResidentKey` | not specified | The two-factor flow already knows the username by the time the passkey is requested |
| `webAuthnPolicyAvoidSameAuthenticatorRegister` | `true` | Prevents a user registering the same authenticator twice, which is what makes an enroll-two policy meaningful |
| `webAuthnPolicyAcceptableAaguids` | empty | Empty permits any authenticator model. Restricting it is a maintenance burden that pays off only if you have a specific reason |
| `webAuthnPolicyCreateTimeout` | `0` | Browser default |

Then set the passwordless block to the same values on these nine fields:

- `webAuthnPolicyPasswordlessRpEntityName`
- `webAuthnPolicyPasswordlessRpId`
- `webAuthnPolicyPasswordlessSignatureAlgorithms`
- `webAuthnPolicyPasswordlessUserVerificationRequirement`
- `webAuthnPolicyPasswordlessAttestationConveyancePreference`
- `webAuthnPolicyPasswordlessAuthenticatorAttachment`
- `webAuthnPolicyPasswordlessAvoidSameAuthenticatorRegister`
- `webAuthnPolicyPasswordlessAcceptableAaguids`
- `webAuthnPolicyPasswordlessCreateTimeout`

The tenth field is the one exception:

| Set | To | Why |
|---|---|---|
| `webAuthnPolicyPasswordlessRequireResidentKey` | `Yes` | Passwordless has no username to work from. The authenticator has to surface the identity itself, which requires a discoverable credential |

On Keycloak 26.7 and later, `webAuthnPolicyPasswordlessRequireResidentKey` is deprecated. Set `webAuthnPolicyPasswordlessResidentKey` to `required` instead.

## Step 3. Confirm FIPS is undisturbed

`ES256` is ECDSA on curve P-256 with SHA-256. It is FIPS-approved, and it is the
algorithm every platform authenticator implements, so restricting to it costs no
compatibility.

This is the point at which operators running a hardened baseline expect trouble
and do not get any. Setting a single approved signature algorithm is the whole
of it.

Confirm the host's crypto policy is still in its FIPS state after the change.
The change is to Keycloak's realm configuration and does not touch the host, so
a difference here indicates something unrelated.

## Step 4. Register the enrollment actions

Two required actions have to exist in the realm before anything can consume
them: `webauthn-register` and `webauthn-register-passwordless`.

Open the realm's Required actions list and confirm both are present. Add any
that are missing. Then set their state:

| Action | Enabled | Default action |
|---|---|---|
| `webauthn-register` | true | false, for now |
| `webauthn-register-passwordless` | **false** | false |

The second row is not an oversight. Leaving the passwordless enrollment action
enabled while the two-factor flow is the bound flow creates a specific failure. A
user who self-enrolls through it receives a credential of a different type,
consumed by a different authenticator provider that is not present in your bound
flow. That user then satisfies no second-factor branch at all and logs in with a
password alone. Enable it when, and only when, you bind the passwordless flow.

Leave `webauthn-register` as a default action set to false until part 4. Part 3
enrolls you, deliberately and alone, so that a mistake affects one account.

## How to verify this part

1. Read the realm configuration back and confirm each value you set is present.
   Reading it back matters. Several of these fields are only written on update,
   and a create that silently succeeded without applying them is a real failure
   mode.
2. Confirm `webAuthnPolicyRpId` matches the name in your browser's address bar
   when you load the login page. Not the hostname of the server. What the
   browser shows.
3. Confirm `webAuthnPolicyUserVerificationRequirement` reads `required`.
4. Confirm `webauthn-register-passwordless` is disabled.
5. Log in normally. Authentication behavior must be unchanged, because no flow
   consumes this policy yet. If anything changed, something else changed too.

## Which assessment objectives this part satisfies

None yet, and the reason is worth stating plainly. No authentication behavior
has changed, so nothing is evidenced.

What this part produces is the configuration record that later objectives cite.
Capture the realm read-back from verification step 1 and keep it. In part 5 it
becomes one half of the artifact for objectives [b], [c] and [d] of CMMC
practice IA.L2-3.5.3:

- **[b]** multifactor authentication is implemented for local access to
  privileged accounts
- **[c]** multifactor authentication is implemented for network access to
  privileged accounts
- **[d]** multifactor authentication is implemented for network access to
  non-privileged accounts

Each of those pairs the read-back with something that shows the configuration
operating. Parts 3 and 4 produce that half.

A screenshot of a settings page is weaker evidence than a configuration
read-back, and it ages badly. Capture the read-back.

Part 3 builds the flow that consumes this policy. Deploy it.

## Sources for this part

| Claim | Where to check it |
|---|---|
| User verification and the AAL2 authenticator requirement | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), section 2.2.1 |
| Synced passkeys permitted at AAL2, which is why attestation is not required | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), sections 3.1.7.4 and Appendix B |
| Relying party identifier definition and credential scoping to origins | [W3C Web Authentication](https://www.w3.org/TR/webauthn-2/), sections 1 and 4 |
| Assessment objectives [a] through [d] | [CMMC Assessment Guide Level 2](https://dowcio.war.gov/Portals/0/Documents/CMMC/AssessmentGuideL2v2.pdf), IA.L2-3.5.3 |
| Policy field names and values | Working implementation against Keycloak 26.5.4, upstream distribution |

---

Previous: [Part 1](01-the-mandate.md)  
Next: [Part 3](03-browser-flow.md)
