# Part 1. What the mandate asks for, and why your assessment did not ask for it

[Back to the series](README.md)

You have been told this control is a purchase. A hardware key for every
employee, an integration project, a vendor to run it, a consultant to write it
up. That is the rumor.

What it actually requires is an afternoon. The software in this series is free to download. The documentation is public. The standard is published by the government
at no cost. The authenticator most of your staff need is already built into the
laptop they are typing on.

> **A note on where this comes from.** Every step in this series has been
> deployed in production and taken through assessment, twice, in different
> environments. Hold anyone giving you advice on this topic to the same
> standard. Two questions before you act on any recommendation:
>
> Has this person actually built the thing they are describing? Not sold it,
> not marketed it, not resold someone else's license. Built it, run it, and
> stood in front of an assessor with it.
>
> Are they charging you for something that is free? The software in this guide
> is free to download. The documentation is public. The standard is published by the
> government at no cost. If the quote in front of you is mostly margin stacked
> on free things, you are not paying for security. You are paying for not
> knowing they were free.
>
> If the first answer is no, or the second is yes, price the advice accordingly.

## What this part achieves

By the end of this part you can state, precisely and with citations, why an
organization can hold a clean assessment against its multifactor authentication
requirements and still fail the first item on the Department's priority list.
You will also be able to tell the difference between replay resistance and
phishing resistance. That distinction is what the rest of the series depends on.

Nothing is deployed in this part. It is the only part where that is true.

## What you need

The documents cited at the end of this part. All of them are published
at no cost. Read item 01 of the Department guidance first. It takes under a
minute.

## The Department ranks this first

The Department of War CIO publishes "Brilliant at the Basics," a ranked list of
cybersecurity practices for the Defense Industrial Base. Phishing-resistant
multifactor authentication is item 01 of the IT list. It sits ahead of asset
inventory, ahead of vulnerability management, ahead of backup and recovery.

The full text of that item:

> Upgrade your authentication mechanisms to require strong phishing-resistant
> MFA methods for user accounts. Moving away from legacy MFA methods such as
> SMS text messages or push notifications forms the foundation of a modern
> security stack. By combining explicit identity verification with
> least-privilege principles, you minimize the utility of compromised
> credentials and significantly reduce the risk of unauthorized access to
> sensitive systems. Raise your organizational resilience with information from
> CISA and modern specifications from the FIDO Alliance.

That is the entire item. There are no bullets and no recommended actions. The
page lists three "Learn more" links under it: FIDO Alliance specifications, FIDO
Alliance passkeys, and CISA hybrid identity guidance. They are pointers, not
requirements. No acceptable authenticator type is named in the requirement
sentences. Not FIDO2. Not WebAuthn. Not PIV or CAC. Not passkeys. The
requirement tells you two things to move away from and names nothing to move
toward.

## Your assessment does not ask for it

CMMC Level 2 assessments are conducted against NIST SP 800-171 Rev 2. Two
requirements in the Identification and Authentication family govern this area.

**3.5.3** reads: "Use multifactor authentication for local and network
access to privileged accounts and for network access to non-privileged
accounts."

**3.5.4** reads: "Employ replay-resistant authentication mechanisms for network
access to privileged and non-privileged accounts."

The discussion accompanying 3.5.3 states that qualifying solutions "include
hardware authenticators providing time-based or challenge-response
authenticators and smart cards."

A hardware time-based authenticator is therefore named, in the requirement's own
discussion, as acceptable multifactor authentication. It also satisfies 3.5.4,
because each code is valid once and a captured code cannot be replayed later.

Neither requirement asks for phishing resistance. The words do not appear.

## The standard says that authenticator is not phishing-resistant

NIST SP 800-63B-4 is the revision that defines the term. It is unambiguous.

From section 3.2.5:

> Authenticators that involve the manual entry of an authenticator output
> (e.g., out-of-band and OTP authenticators) SHALL NOT be considered
> phishing-resistant because the manual entry does not bind the authenticator
> output to the specific session being authenticated.

A time-based one-time password is manually entered. The standard excludes it by
name.

## Both things are true at once

An organization can deploy a time-based one-time password, satisfy 3.5.3,
satisfy 3.5.4, pass its assessment, and still be running precisely what item 01
instructs it to move away from.

This is not a contradiction and it is not anyone's error. The requirements were
written when replay resistance was the meaningful distinction, and against that
bar a one-time password is a genuine improvement over a password alone. It was the
right answer for a long time. It is simply not the property being asked for now.

The practical consequence is that passing your assessment tells you nothing
about whether you have met item 01. You have to check separately.

## Replay resistance and phishing resistance are different properties

These are confused constantly, and the confusion is why so many organizations
believe they are finished.

**Replay resistance** means a captured authenticator output cannot be reused
later. A one-time password satisfies this. Capture it after its window closes and it
is worthless.

**Phishing resistance** means the output cannot be obtained by an impostor
verifier in the first place. A one-time password fails this. An attacker operating a
proxy in front of a convincing lookalike site collects the code from the user
and relays it to the real verifier inside its validity window. The code was
never replayed. It was used once, correctly, by the wrong party.

SP 800-63B-4 section 3.2.5 defines the property directly:

> Phishing resistance is the ability of the authentication protocol to prevent
> the disclosure of authentication secrets and valid authenticator outputs to
> an impostor verifier (i.e., an attacker fraudulently posing as the verifier)
> without relying on the vigilance of the claimant.

The closing clause carries the weight. Any control that depends on a user
noticing a wrong domain name is reliance on vigilance. A phishing-resistant
protocol has to work when the user is tired, rushed, and completely fooled.

## Only two mechanisms qualify

Section 3.2.5 identifies two ways to achieve the property.

**Channel binding.** Cryptographic authentication conducted over
client-authenticated TLS. PIV and CAC cards are the examples the standard gives.

**Verifier name binding.** In the standard's words: "An authentication protocol
with verifier name binding SHALL establish an authenticated protected channel
with the verifier. The protocol SHALL then generate an authenticator output that
is cryptographically bound to a verifier identifier that is authenticated as part
of the protocol." WebAuthn and FIDO2 are the example given.

This series builds the second one. It requires no card issuance, no reader
hardware, and no middleware.

## What makes WebAuthn work

The W3C Web Authentication specification defines a Relying Party Identifier as a
valid domain string identifying the relying party. Credentials are scoped to it.
From section 1 of the specification:

> the public key credential can only be accessed by origins belonging to that
> Relying Party. This scoping is enforced jointly by conforming User Agents and
> authenticators.

That sentence is the entire control. The browser will not release the credential
to an origin outside that scope. A user who lands on a lookalike domain cannot
present their passkey to it.

This is also why one configuration value in part 2 matters more than all the
others, and why getting it wrong produces a system that appears configured and
authenticates nobody.

## Assurance level, and what else it constrains

SP 800-63B-4 expresses authentication strength as Authenticator Assurance
Levels. AAL2 is the level that applies to most work of this kind. Section 2.2
states three things worth carrying forward:

> At AAL2, authentication SHALL use either a multi-factor authenticator or a
> combination of two separate authentication factors.

> Verifiers SHALL offer at least one phishing-resistant authentication option at
> AAL2.

> A definite reauthentication overall timeout SHALL be established, which SHOULD
> be no more than 24 hours at AAL2. The inactivity timeout SHOULD be no more
> than 1 hour.

The third is a session management requirement, not an authenticator requirement.
It is the half of AAL2 that implementations routinely skip. Part 5 returns to
it.

One further point changes what this costs. Sections 3.1.7.4 and Appendix B
permit syncable authenticators at AAL2. Syncable authenticators are restricted
only at AAL3. In plain terms, a passkey held in a platform credential manager
and available across a user's devices is acceptable for this purpose. You do not
need to buy hardware keys for every user. The authenticator most of your staff
need is already built into the laptop they are typing on.

## Which assessment objectives this part satisfies

None.

Nothing has been configured, so nothing is evidenced. CMMC practice
IA.L2-3.5.3 carries four assessment objectives, [a] through [d]. Part 2 produces
the configuration record they cite, part 3 produces the first live proof, part 4
closes objective [d], and part 5 assembles the pack.

The one objective worth reading now is [a], that privileged accounts are
identified. No configuration in this series satisfies it. It is satisfied by a
document you write. Knowing that in part 1 is better than discovering it in part
5.

## Where this leaves you

Two statements you can now make and support:

1. A clean assessment against 3.5.3 and 3.5.4 does not establish
   phishing-resistant authentication, because neither requirement asks for it
   and the standard defining the term excludes the authenticator both
   requirements accept.
2. Meeting item 01 means deploying either channel binding or verifier name
   binding. For most organizations, verifier name binding by way of WebAuthn is
   within reach and requires no purchase.

Part 2 configures it. Deploy it.

## Sources for this part

| Claim | Where to check it |
|---|---|
| Item 01 text and its position in the ranking | [Department of War CIO, "Brilliant at the Basics,"](https://dowcio.war.gov/brilliantbasics/) IT list item 01 |
| 3.5.3 and 3.5.4 requirement text, and the discussion naming hardware time-based authenticators | [NIST SP 800-171 Rev 2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-171r2.pdf), section 3.5 |
| Assessment objectives [a] through [d] | [CMMC Assessment Guide Level 2](https://dowcio.war.gov/Portals/0/Documents/CMMC/AssessmentGuideL2v2.pdf), IA.L2-3.5.3 |
| Phishing resistance definition, the exclusion of manually entered outputs, channel binding and verifier name binding | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), section 3.2.5 |
| AAL2 authenticator requirement, the phishing-resistant option requirement, session timeouts | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), sections 2.2.1 to 2.2.3 |
| Syncable authenticators permitted at AAL2 | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), sections 3.1.7.4 and Appendix B |
| Credential scoping to origins | [W3C Web Authentication](https://www.w3.org/TR/webauthn-2/), section 1 |
| Background, not quoted in this part: phishing-resistant MFA is the most secure form of MFA | [CISA, Implementing Phishing-Resistant MFA](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf), October 2022 |
| Background, not quoted in this part: federal agencies must require phishing-resistant MFA for staff, contractors and partners | [OMB Memorandum M-22-09](https://www.whitehouse.gov/wp-content/uploads/2022/01/M-22-09.pdf), January 2022 |

Revision numbers are cited deliberately. SP 800-171 has more than one revision in
circulation and assessments today are conducted against Rev 2. SP 800-63B changed
its AAL2 session timeouts between Rev 3 and Rev 4. A reader checking a different
revision finds different text and concludes the guide is wrong.

---

Next: [Part 2](02-webauthn-policy.md)
