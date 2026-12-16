# Part 4. Enrollment, and the gate you have to wait at

[Back to the series](README.md)

Rolling this out to the whole company is where the control is supposed to become
a project. The configuration in this part is minutes of work on top of the
afternoon you already spent.

What is not an afternoon is waiting for people to enroll. That part takes as
long as it takes real people to log in, and nothing you buy shortens it. This
part ends at a gate. What you are waiting for is people.

## What this part achieves

At the end of this part every active user in the realm has been prompted to
enroll a passkey, the fallback factor is still working for anyone who has not yet
done so, and you have a query that tells you when the rollout is complete.

At no point in this part is the organization in a weaker position than it started
in.

## Prerequisites

Part 3 complete. Both the lockout test and the regression test passing. You
personally enrolled with two authenticators.

Tell your users before you start. The enrollment prompt appears at their next
login and it asks them to do something with their fingerprint reader or their PIN
that they have not been asked to do before. A two-sentence message the day before
removes most of the support load.

## Step 1. Understand what the default action does not do

Set `webauthn-register` as a default action for the realm.

Then read this carefully: **a default action applies only to users created after
you set it.** Keycloak does not apply it retroactively to accounts that already
exist.

This is the single most common reason an organization believes it has enforced
something it has not. The realm displays the action as a default, the setting is
plainly enabled, and the entire existing user base is never prompted. Six months
later somebody checks and finds nobody enrolled.

If your realm is new and has no users yet, the default action is sufficient. For
every other realm, step 2 is the actual enforcement mechanism.

## Step 2. Push the enrollment action onto existing users

For each existing user, add `webauthn-register` to that user's required actions
directly. Four rules govern this. Each one corresponds to a way it goes wrong.

**Fetch every user, not the first page.** The user listing endpoint applies a
default page size. On a realm larger than one page you receive a partial list,
the tail of your user base is never touched, and nothing reports an error. Query
the user count first and pass it as the maximum.

**Union, do not replace.** A user may already have pending required actions such
as a password update or an email verification. Writing your action as the whole
list silently discards them. Add to the existing list.

**Skip users who already hold a passkey.** Otherwise every run of your enrollment
process re-adds the action to people who have already completed it, and they are
prompted to enroll again, forever. Check each user's credentials first and skip
anyone already holding a WebAuthn credential.

**Exclude service accounts and disabled accounts.** A service account
authenticates with client credentials and cannot satisfy an interactive required
action. Handing it one breaks the integration that depends on it. Exclude them by
naming convention, and exclude disabled accounts at the same time, since there is
no value in prompting an account nobody uses.

## Step 3. Keep the fallback working

Change nothing about the OTP branch in this part.

Users who have not yet enrolled are still challenged for their one-time password.
They keep satisfying 3.5.3 the entire time. The organization is never, at
any point in this rollout, in a weaker position than it started in.

That property is what makes the rollout safe to run at whatever pace your users
manage, rather than at a pace you have to force.

## Step 4. The gate

The rollout is complete when every active, non-service user in the realm holds a
WebAuthn credential.

Build the query that answers this and run it periodically:

1. Enumerate users in the realm.
2. Exclude service accounts and disabled accounts.
3. For each remaining user, retrieve their credentials.
4. List every user whose credentials do not include a WebAuthn credential.

When that list is empty, you may proceed to part 5. Until it is empty, you may
not, and part 5 explains exactly what happens if you do.

Keep the output of this query on the day it first returns empty. It is evidence.

## Step 5. Write the privileged account list

While you are enumerating users anyway, write the document that lists which
accounts are privileged and why.

This is objective [a] of the practice. No configuration in this series satisfies
it and no tool produces it for you. It is short. Write it now, while the
enumeration is in front of you, rather than in part 5 under time pressure.

## How to verify this part

1. Pick three users who have not yet enrolled. Confirm each has
   `webauthn-register` pending on their account.
2. Pick a user who enrolled yesterday. Confirm the action is no longer pending on
   their account, so they will not be asked again.
3. Confirm your service account integrations still authenticate.
4. Confirm a not-yet-enrolled user is still challenged for their one-time
   password at login.
5. Run the gate query. Record the number outstanding. This is your rollout
   progress metric and the same query closes part 5.

## Which assessment objectives this part satisfies

For CMMC practice IA.L2-3.5.3:

| Objective | Requirement text | Artifact from this part |
|---|---|---|
| [a] | privileged accounts are identified | The document from step 5. Not a system export |
| [d] | multifactor authentication is implemented for network access to non-privileged accounts | The gate query output for the user-facing realm, on the day it first returns empty, paired with the realm read-back from part 2 |

Objective [d] is supported by the query output itself rather than by an
assertion. That is the difference between showing an assessor a setting and
showing them the population it applies to.

Objectives [b] and [c] were begun in part 3 for privileged accounts. Part 5
assembles all four into one pack.

Do not disable anything yet. Wait for the gate. Then deploy part 5.

## Sources for this part

| Claim | Where to check it |
|---|---|
| 3.5.3 requirement text | [NIST SP 800-171 Rev 2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-171r2.pdf), section 3.5 |
| Assessment objectives [a] through [d] | [CMMC Assessment Guide Level 2](https://dowcio.war.gov/Portals/0/Documents/CMMC/AssessmentGuideL2v2.pdf), IA.L2-3.5.3 |
| Required action behavior, user listing pagination, credential checks | Working implementation against Keycloak 26.5.4, upstream distribution |

---

Previous: [Part 3](03-browser-flow.md)  
Next: [Part 5](05-retire-fallback-and-evidence.md)
