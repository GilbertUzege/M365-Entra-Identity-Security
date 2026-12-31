# Microsoft 365 / Entra ID Identity Security Lab

**Assessed a Microsoft 365 tenant's identity and email security, built and tested new controls, then detected and responded to a simulated account compromise.**

![Entra ID](https://img.shields.io/badge/Entra_ID-P2-0078D4) ![Conditional Access](https://img.shields.io/badge/Conditional_Access-6_policies-0A66C2) ![PIM](https://img.shields.io/badge/PIM-Just--in--time-5C2D91) ![Defender](https://img.shields.io/badge/Defender_for_Office_365-Plan_2-2E7D32) ![PowerShell](https://img.shields.io/badge/PowerShell-Graph_%7C_Exchange-012456)

| Before: risk policy in report-only | After: risk policy enforced |
|---|---|
| ![MFA registration offered through Tor](screenshots/09-tor-user2.png) | ![Sign-in blocked](screenshots/17-tor-blocked.png) |
| A sign-in through Tor with only a password reached the MFA registration screen | The same kind of sign-in was blocked |

**Full report:** [Markdown](docs/SECURITY-REPORT.md) · [PDF](docs/SECURITY-REPORT.pdf)

## Contents

[What I did](#what-i-did) · [Results](#results) · [How it works](#how-it-works) · [Tech stack](#tech-stack) · [Findings](#findings) · [Walkthrough](#walkthrough) · [Mistakes testing caught](#mistakes-testing-caught) · [Limitations](#limitations) · [Next steps](#next-steps) · [What I learned](#what-i-learned)

## What I did

* **Audited the tenant first**, recording licences, users, existing policies and Secure Score before building any controls.
* **Built six Conditional Access policies**, tested them with What If and real sign-ins, and enforced three: MFA, risky sign-ins and MFA registration.
* **Simulated a stolen password through the Tor network**, then investigated the alerts, confirmed the compromise and remediated the account.
* **Demonstrated just-in-time admin access** with Privileged Identity Management: time-limited, approved and justified.
* **Configured Defender for Office 365**: Safe Links, Safe Attachments and anti-phishing.
* **Ran a phishing simulation** with automatic training for the user who fell for it.

## Results

| Check | Before | After |
|---|---|---|
| MFA enforced for the test group | No | **Yes** |
| Risky sign-in with a correct password, no MFA registered | Reached MFA registration | **Blocked** |
| MFA registration from outside allowed countries | Not restricted | **Blocked by policy** (confirmed with What If) |
| Phishing threshold | 1 (Standard) | **2 (Aggressive)** |
| Impersonation protection | Off | **On, quarantine** |
| Clicking through Safe Links warnings | Allowed | **Not allowed** |
| Admin access | Permanent only | **Just-in-time model demonstrated** |
| Secure Score (whole tenant) | 40.1% | 40.1% |

Improvements apply to three test accounts. That is the main reason Secure Score did not move: it measures the whole tenant, and it can take time to update.

| Secure Score before | Secure Score after |
|---|---|
| ![Secure Score before](screenshots/05-secure-score-before.png) | ![Secure Score after](screenshots/33-secure-score-after.png) |

## How it works

```mermaid
flowchart LR
    A["Sign-in attempt"] --> B{"CA04<br/>Medium or high risk?"}
    B -- "Yes" --> C["Fresh MFA required<br/>No MFA registered: blocked"]
    B -- "No" --> D["CA01<br/>MFA required"]
    C --> E["Access"]
    D --> E
    R["Registering a new<br/>MFA method"] --> F{"CA06<br/>Allowed country?"}
    F -- "No" --> X["Blocked"]
    F -- "Yes" --> G["Registration allowed"]
    E --> P["Admin task"] --> Q["PIM: reason, MFA,<br/>approval, 1 hour limit"]
```

The diagram is simplified: Microsoft evaluates all matching policies together, not one after another.

| Policy | What it does | Threat it addresses | State |
|---|---|---|---|
| **CA01** | Requires MFA | Stolen or guessed password | Enforced |
| **CA02** | Blocks sign-ins from outside allowed countries | Foreign sign-ins | Report-only |
| **CA03** | Requires a compliant device | Unmanaged devices | Report-only |
| **CA04** | Requires fresh MFA when sign-in risk is medium or high | Anonymous networks, unusual sign-ins | Enforced |
| **CA05** | Requires remediation when user risk is high | Compromised accounts | Report-only |
| **CA06** | Blocks MFA registration from outside allowed countries | Attacker registering their own phone | Enforced |

Every policy targets a test group and excludes an emergency access account, so a mistake cannot lock out all administrators.

## Tech stack

| Tool | How I used it |
|---|---|
| **Microsoft Entra ID P2** | Identity platform for users, groups, roles and sign-in logs |
| **Conditional Access** | If/then rules that decide whether a sign-in is allowed, blocked or needs MFA |
| **Entra ID Protection** | Detects risky sign-ins and risky users |
| **Privileged Identity Management** | Grants admin roles only when needed, for a limited time |
| **Defender for Office 365 Plan 2** | Safe Links, Safe Attachments and anti-phishing |
| **Attack Simulation Training** | Sends a safe phishing test and assigns training |
| **Microsoft Graph PowerShell** | Checks and exports policies, roles and risk data |
| **Exchange Online PowerShell** | Checks and exports the email protection settings |
| **What If tool** | Predicts which Conditional Access policies would apply to a sign-in |
| **Tor Browser** | Simulates a sign-in from an anonymous network |

## Findings

| # | Finding | Why it matters | What I did | Risk | Status |
|---|---|---|---|---|---|
| 1 | 17 permanent Global Administrators | One stolen admin account can expose the whole tenant. Microsoft recommends [fewer than five](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/best-practices) | Demonstrated PIM as a safer model | High | Open |
| 2 | No enabled policy required MFA for ordinary users | A stolen password could be enough to sign in | Enforced CA01 | High | Fixed for test group |
| 3 | No automatic response to risky sign-ins | Risk could be detected, but no policy acted on it | Enforced CA04 | High | Fixed for test group |
| 4 | A Global Administrator was exempt from the legacy authentication block | Older protocols cannot ask for MFA | Reported | High | Open |
| 5 | MFA registration could be reached with only a password | An attacker might add their own phone | Enforced CA04 and CA06 | Medium | Fixed for test group |
| 6 | Impersonation protection was off | Emails posing as a known person are harder to stop | New anti-phishing policy | Medium | Fixed for test users |
| 7 | Users could click through Safe Links warnings | A warning only helps if it cannot be ignored | New Safe Links policy | Medium | Fixed for test users |
| 8 | Authenticator was disabled while text codes were offered | Text codes are easier to intercept or phish | Enabled Authenticator for the test group | Medium | Partly fixed |

## Walkthrough

### 1. Baseline: what was already there

Seven policies existed, but only two were on: one blocked legacy authentication, the other required MFA for guests. Security defaults were off, so ordinary users had no enforced MFA.

![Conditional Access policies before the lab](screenshots/04-ca-before.png)

### 2. Conditional Access: predict, observe, enforce

I tested the first three policies in stages instead of switching them straight on.

**Predict.** The What If tool showed which policies would apply. From a blocked country, all three applied. From an allowed country, the location block did not.

| Blocked country | Allowed country |
|---|---|
| ![All three policies apply](screenshots/06-what-if.png) | ![Location block does not apply](screenshots/06b-what-if-allowed.png) |

**Observe.** A real sign-in in report-only mode showed what would have happened, without affecting the user.

![Report-only results](screenshots/07-report-only.png)

**Enforce.** With CA01 on, a new user was forced to register MFA. After approval, the log recorded CA01 as **Success**.

| Registration forced | Policy satisfied |
|---|---|
| ![Forced MFA registration](screenshots/08c-ca01-forces-registration.png) | ![CA01 success](screenshots/08-ca01-enforced.png) |

The first screen offered a text code instead of an authenticator app, which led to finding 8. I enabled Microsoft Authenticator for the test group.

| Authenticator disabled | Authenticator enabled for one group |
|---|---|
| ![Methods before](screenshots/08d-auth-methods-before.png) | ![Methods after](screenshots/08e-auth-methods-after.png) |

### 3. ID Protection: detect and respond to a compromised account

I signed in to a test account through Tor with its correct password, then handled the alerts like a SOC analyst.

**Detect.** ID Protection flagged the sign-ins as coming from anonymous IP addresses. The location moved from the United States to Austria to the Netherlands within 15 minutes.

![Risk detections](screenshots/11-risk-detections.png)

**Confirm.** The password was correct, the network was anonymous and no MFA stood in the way, so I confirmed the account as compromised. Its risk rose to **High**.

![User confirmed as compromised](screenshots/13-user2-compromised.png)

**Remediate.** An administrator password reset cleared the risk. A second account had passed MFA during my own test, so I dismissed its risk as a known false positive.

![Final risk states](screenshots/14b-all-risk-cleared.png)

**Prevent.** With CA04 enforced, I repeated the Tor sign-in. It was blocked, and the log shows CA04 was not satisfied.

![Sign-in log for the blocked attempt](screenshots/17b-ca04-log.png)

**Add a second layer.** CA06 protects MFA registration itself, for foreign sign-ins that are not flagged as risky.

![CA06 applies to the registration action](screenshots/16a-ca06-what-if.png)

#### How I identified the Tor sign-ins

No log field says "Tor". I combined several fields and compared them with the same user's normal sign-ins.

| Field | Normal sign-ins (10) | Tor sign-ins (10) |
|---|---|---|
| IP addresses | 1 | 5 |
| Countries | 1 | 4 |
| Browser version | Firefox 162.0 | Firefox 153.0 |
| Risk level | None | Medium or high |
| Risk event | None | `anonymizedIPAddress` on 6 of 10 |

**The error code shows the control working.** Before CA04 was enforced, the log recorded `50072`: the user must enrol in MFA. Afterwards it recorded `53004`: registration refused because of risk.

**The risk event alone is not enough.** Four of the ten Tor sign-ins had no risk event but still showed medium risk, so I search on both fields.

**Limits.** The browser version is only a supporting clue, because one person can use two browsers. An anonymous IP can also be a VPN or proxy, so the address should be checked against Tor's own records.

### 4. PIM: admin rights only when needed

I made a test account *eligible* for the Security Reader role. It had no extra access until a request was approved, and each activation is limited to one hour.

| Rules: 1 hour, MFA, reason, approval | Request waiting for approval |
|---|---|
| ![PIM settings](screenshots/18-pim-settings.png) | ![PIM approval](screenshots/21-pim-approval.png) |

| Before: access denied | After: read-only access |
|---|---|
| ![Access denied](screenshots/20-pim-before.png) | ![Access granted](screenshots/22-pim-after.png) |

The **New policy** button stays greyed out after activation. The role can read settings but not change them, which is least privilege in practice.

### 5. Defender for Office 365: protect the inbox

**Anti-phishing.** The default policy had impersonation protection off and the lowest threshold. My first version still had two actions set to `NoAction`, so I corrected them to quarantine.

| Default policy |
|---|
| ![Anti-phishing before](screenshots/23b-antiphish-before.png) |

| First version, incomplete | Corrected |
|---|---|
| ![Two actions set to NoAction](screenshots/26a-antiphish-noaction.png) | ![All actions set to quarantine](screenshots/26b-antiphish-fixed.png) |

**Safe Links.** The new policy scans links and removes the option to ignore a warning. After I turned rewriting on, links in new emails were routed through Microsoft.

![Safe Links policy](screenshots/24-safe-links.png)

![Rewritten link](screenshots/27-safe-links-test.png)

**Safe Attachments** was already set to block. I verified it and do not claim it as an improvement.

### 6. Phishing simulation: test the human side

Microsoft's simulation tool sent a fake HR email to three test accounts. I played a different response for each one.

![Simulated phishing email](screenshots/29-phishing-email.png)

*Simulated email sent by Microsoft Attack Simulation Training. Not a real DocuSign message.*

**Warning signs:** an unrelated sender domain, an unfilled `[Department]` field, the wrong year, and a vacation subject with a non-disclosure agreement in the body.

| Entered a made-up password: sent to a lesson | Reported it: thanked |
|---|---|
| ![Lesson page](screenshots/30-landing-page.png) | ![Report confirmation](screenshots/30b-user-reported.png) |

Defender recorded all three responses and assigned two training courses to the user who fell for it.

![Simulation results](screenshots/31-simulation-results.png)

## Mistakes testing caught

Four controls looked finished in the portal but were not working as intended.

| Looked finished because | Actual problem | How I found it |
|---|---|---|
| CA02 and CA03 existed | They were not assigned to anyone | What If showed only CA01 applying |
| CA02 had a location exclusion | It excluded *trusted* IP ranges, not my allowed countries | What If still blocked an allowed country, then Graph PowerShell showed why |
| Impersonation protection was on | Two actions were set to `NoAction` | Exchange Online PowerShell |
| Safe Links was on | Links were not being rewritten | A test email, then PowerShell |

| Only one of three policies applied | An allowed country was still blocked | URL rewriting was disabled |
|---|---|---|
| ![Unassigned policies](screenshots/06a-what-if-misconfigured.png) | ![Wrong exclusion](screenshots/06c-what-if-ca02-misconfigured.png) | ![Rewriting disabled](screenshots/27c-url-rewrite-disabled.png) |

## Limitations

* The policies cover three test accounts in a shared tenant, not all users.
* CA02, CA03 and CA05 are still in report-only mode.
* CA06 was confirmed to block with What If, not in a live sign-in.
* Impersonation protection was configured, but no test message triggered it.
* Safe Links was shown rewriting links, not blocking a dangerous one.
* I scripted the phishing responses, so the results do not measure real behaviour.

## Next steps

1. Reduce Global Administrators to fewer than five and move the rest to PIM.
2. Remove the administrator exemption from the legacy authentication block.
3. Require MFA for all administrators, then for all users in stages.
4. Extend the risk, registration and email policies to everyone.
5. Finish the move to the authentication methods policy and retire text codes.

## What I learned

* **A policy that exists is not a policy that works.** Four of my controls looked complete in the portal but had a gap. I now check the settings with PowerShell and test the result.
* **A block policy needs two tests.** Testing CA02 only from a blocked country passed, even though it would also have blocked legitimate users. It has to be tested from an allowed country too.
* **Filters can hide evidence.** A low-risk alert about a suspicious authenticator approval was invisible in the portal, because the view showed only medium and high. It appeared in my PowerShell export.
* **Remediated and dismissed are different decisions.** One means the account was made safe again. The other means no fix was needed, so the reason must be written down.
* **A flat score can be the honest result.** Secure Score did not change, and reporting that is more useful than hiding it.

## Repository layout

| Path | What it is |
|---|---|
| [`docs/SECURITY-REPORT.md`](docs/SECURITY-REPORT.md) | Full report: findings, incident walkthrough, MITRE ATT&CK mapping and recommendations |
| [`docs/SECURITY-REPORT.pdf`](docs/SECURITY-REPORT.pdf) | The same report as a PDF |
| [`screenshots/`](screenshots/) | Redacted evidence, numbered in the order of the lab |

## Disclaimer

All simulated attacks were run by me against dedicated test accounts. Tenant names, account domains and IDs are redacted, and raw exports are not published.
