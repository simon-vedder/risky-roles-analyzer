# Reference: what the report says

Every column the audit fills in, and what each value means. The script holds no state of its own,
so this is the whole vocabulary.

## Where the state lives

**Nowhere.** One run is one point in time. Nothing is written into the tenant, no tag is set, no
resource is created, and there is no file the next run reads. Two runs a week apart share
nothing but the tenant they looked at.

The deliverable is one self-contained HTML file with no external resources. It works offline and
it can be mailed to the person who owns the assignment.

## Severity

A score, not a label, so you can argue with it. The bands:

| Band | From |
|---|---|
| `Critical` | 9.0 |
| `High` | 7.0 |
| `Medium` | 5.0 |
| `Low` | 3.0 |

The score is a base per role, multiplied by scope breadth, then adjusted:

| Input | Effect |
|---|---|
| root or tenant scope | ×1.0 |
| management group | ×0.95 |
| subscription | ×0.85 |
| resource group | ×0.65 |
| single resource | ×0.45 |
| PIM eligible | −1.5 |
| application or managed identity | +0.5 |
| principal cannot sign in | −2.0 |

The score expresses live blast radius. Whether an assignment should exist at all is a separate
question, which is why `ActivityStatus` is its own column.

## AssignmentType

| Value | Meaning |
|---|---|
| `Permanent` | held outright, active right now |
| `Eligible` | PIM eligibility. Nothing is active until somebody activates it |
| `Activated` | a PIM eligibility that is currently activated |

## ActivityStatus

Whether the holder could use the access at all. Separate from severity on purpose: a disabled
account with Global Administrator is still an assignment somebody has to explain.

| Value | Meaning |
|---|---|
| `Active` | the principal can sign in and has valid credentials |
| `Disabled` | the account is disabled |
| `Account disabled` | the user object is disabled |
| `App registration deactivated` | the registration carries the disabled flag |
| `NoValidCredential` | an application whose credentials have all expired |
| `No password or certificate credentials` | an application that never had any |
| `BlockedByMicrosoft` | Microsoft has blocked the principal |
| `Group` | the holder is a group, so activity belongs to its members |
| `Could not load credential info` | the query failed; the row says so rather than guessing |
| `Unknown`, `Other` | no activity signal available |

## ProtectedReason

A row that carries one is reported and never removed. The report shows the reason instead of a
removal command.

| Reason | Why |
|---|---|
| `Inherited through group '<name>'` | the fix is the group's assignment or the membership, both of which are yours to change deliberately |
| `PIM eligibility, manage it in PIM` | removing the assignment would not remove the eligibility |
| `PIM activation, deactivate or remove the eligibility in PIM` | the same, for an active one |
| `Break-glass account` | named by you with `-BreakGlassAccount` |
| `Identity running this audit` | a tool that can cut its own access is a tool that locks you out |

## What counts as privileged

- the built-in roles in the catalogue, including the ones BloodHound treats as dangerous
- custom roles that grant a risky action, judged by the action and not the name
- anything you add with `-AdditionalAzureRole` or `-AdditionalEntraRole`

The catalogue of roles, risky actions and weights is one data file in the repository, meant to be
read and disagreed with.

## What it never does

- write anything to the tenant. There is no write path in the script
- run a removal command. The report hands you one; running it is a separate act
- store findings between runs
