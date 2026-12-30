# Microsoft 365 / Entra ID Identity Security Lab

I assessed a Microsoft 365 tenant's identity and email security, built and tested new controls on dedicated test accounts, then responded to a simulated account compromise.

**[Read the full security report](docs/SECURITY-REPORT.md)** or **[download the PDF](docs/SECURITY-REPORT.pdf)**

## What I did

- Built six Conditional Access policies, tested them in report-only mode, and enforced three: MFA, risky sign-ins and MFA registration.
- Simulated a stolen password through the Tor network, then investigated, contained and remediated the account.
- Demonstrated just-in-time, approved admin access as an alternative to standing rights, using Privileged Identity Management.
- Configured Safe Links, Safe Attachments and anti-phishing policies in Defender for Office 365.
- Ran a credential harvest phishing simulation with follow-up training.

## Key result

The same test, before and after enforcing the risk-based policy:

| Policy state | Sign-in through Tor with a correct password |
|---|---|
| Report-only | Reached the MFA registration screen |
| Enforced | **Blocked** |

## Main findings

| Finding | Risk | Status |
|---|---|---|
| 17 permanent Global Administrators | High | Open |
| No enabled policy required MFA for ordinary users | High | Fixed for test group |
| No automatic response to risky sign-ins | High | Fixed for test group |
| A Global Administrator exempt from the legacy authentication block | High | Open |

The report covers all eight findings, with evidence and recommendations.

## Problems that testing caught

| Looked finished | Actual problem | How I found it |
|---|---|---|
| Two Conditional Access policies existed | They were not assigned to anyone | What If tool |
| A location policy had an exclusion | It excluded trusted IP ranges, not my allowed countries | Graph PowerShell |
| Impersonation protection was on | Two actions were set to `NoAction` | Exchange Online PowerShell |
| Safe Links was on | Links were not being rewritten | Test email |

## Tech stack

- Microsoft Entra ID P2: Conditional Access, ID Protection, Privileged Identity Management
- Microsoft Defender for Office 365 Plan 2, including Attack Simulation Training
- Microsoft Graph PowerShell and Exchange Online PowerShell
- Tor Browser, for simulating a risky sign-in

## Limitations

The policies cover three test accounts in a shared tenant, so Secure Score stayed at 40.1%. Three policies remain in report-only mode, and the phishing responses were scripted. The report lists what was and was not proven.

## Privacy

Tenant names, account domains and IDs are redacted. Raw exports are not included. All simulated attacks targeted test accounts only.
