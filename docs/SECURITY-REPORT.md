# Microsoft 365 / Entra ID Identity Security Report

- **Author:** Gilbert Uzege
- **Assessment dates:** 28 to 30 December 2026
- **Environment:** Microsoft 365 E5 Developer tenant, shared, 96 user accounts at baseline
- **Accounts used for testing:** three dedicated test accounts and one emergency access account

> Tenant names, account domains and IDs have been removed. All attack activity was simulated by the author against test accounts only.

## 1. Executive summary

This assessment reviewed how well a Microsoft 365 tenant protects its users against stolen passwords, risky sign-ins, excessive admin rights and phishing. New controls were then built and tested on three test accounts.

The two most serious problems were **17 permanent Global Administrators** and **no enabled policy requiring multifactor authentication (MFA) for ordinary users**. Before the work, a stolen password could have been enough to sign in as an ordinary user, and nothing in Conditional Access responded to a risky sign-in.

For the test accounts, MFA is now enforced, risky sign-ins must pass MFA again, and email impersonation protection is on. The clearest proof is a repeated test. A sign-in through the Tor network with a correct password first reached the MFA registration screen. After the risk policy was enforced, the same kind of sign-in was blocked.

The tenant as a whole has not yet improved. Secure Score stayed at 40.1%, because the new policies cover only three users. The next steps are to reduce the number of Global Administrators, close an exemption held by one of them, and roll the tested policies out in stages.

### Findings at a glance

| # | Finding | Risk | Status |
|---|---|---|---|
| 1 | 17 permanent Global Administrators | High | Open |
| 2 | No enabled policy required MFA for ordinary users | High | Fixed for test group |
| 3 | No automatic response to risky sign-ins | High | Fixed for test group |
| 4 | A Global Administrator is exempt from the legacy authentication block | High | Open |
| 5 | MFA registration could be reached with only a password, through Tor | Medium | Fixed for test group |
| 6 | Impersonation protection was off | Medium | Fixed for test users |
| 7 | Users could click through Safe Links warnings | Medium | Fixed for test users |
| 8 | Authenticator was disabled while text codes were offered | Medium | Partly fixed |

Ratings are the author's judgement of likelihood and impact, not a formal score.

## 2. Scope and method

| Area | Tools |
|---|---|
| Sign-in protection | Conditional Access, ID Protection |
| Admin access | Privileged Identity Management (PIM) |
| Email protection | Defender for Office 365 Plan 2 |
| User awareness | Attack Simulation Training |
| Evidence | Microsoft Graph PowerShell, Exchange Online PowerShell, sign-in logs |

Each control followed the same steps: record the current state, build the control for test accounts only, test it, enforce it where safe, then check the result in the logs.

An emergency access account was created first and excluded from the new Conditional Access policies. Its sign-in was tested before anything was enforced, so a mistake could not lock out every administrator.

## 3. Detailed findings

### Finding 1: 17 permanent Global Administrators

**Risk:** High. **Status:** Open.

**What was found.** A role audit listed 17 accounts with active Global Administrator rights, including the emergency account created for this lab. Before the lab there were 16. Microsoft recommends [fewer than five](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/best-practices).

**Why it matters.** Each of these accounts has near-complete control of the tenant at all times. One stolen admin account is enough for a full compromise.

**What was done.** No administrator was removed, because the tenant is shared. A safer model was demonstrated with PIM. A test account was made *eligible* for the Security Reader role, with a one-hour limit, MFA, a written reason and approval.

| Step | Result |
|---|---|
| Before activation | Access to Conditional Access policies denied |
| Request at 11:53, approved at 11:57 | Role activated for up to one hour |
| After activation | Policies readable, "New policy" unavailable |

**Recommendation.** Review all 17 accounts with the tenant owner. Move the admins who still need the role to PIM, and keep only emergency accounts permanently active.

![PIM activation settings for Security Reader](../screenshots/18-pim-settings.png)
![Access denied before activation](../screenshots/20-pim-before.png)
![Read-only access after activation](../screenshots/22-pim-after.png)

### Finding 2: No enabled policy required MFA for ordinary users

**Risk:** High. **Status:** Fixed for the test group.

**What was found.** Security defaults were off. Of seven Conditional Access policies, only two were enabled: one blocked legacy authentication, and one required MFA for guests.

**Why it matters.** A stolen or guessed password could be enough to sign in as an ordinary user.

**What was done.** `CA01-Require-MFA-TestGroup` was built in report-only mode, tested, then enforced. In report-only mode, the sign-in log showed that MFA would have been required. After enforcement, a sign-in that stopped at the MFA prompt was logged as interrupted, and an approved sign-in recorded CA01 as **Success**.

**Recommendation.** Extend CA01 to all users in stages, starting with administrators.

![Policies before the lab](../screenshots/04-ca-before.png)
![CA01 enforced and satisfied](../screenshots/08-ca01-enforced.png)

### Finding 3: No automatic response to risky sign-ins

**Risk:** High. **Status:** Fixed for the test group.

**What was found.** Both existing risk-based policies were disabled. Risk could be detected, but no Conditional Access policy acted on it.

**What was done.** `CA04-MFA-Risky-SignIn` now requires fresh MFA for every medium or high-risk sign-in. It was tested by signing in through Tor before and after enforcement, using a test account with no MFA registered.

| Time (30 December) | CA04 state | Result with the correct password |
|---|---|---|
| 12:55 AM | Report-only | Reached the MFA registration screen |
| 10:09 AM | Enforced | Blocked, error 53004 |

**Recommendation.** Extend CA04 to all users once they have registered for MFA. Then test and enforce `CA05-Remediate-High-Risk-User`, which is still in report-only mode.

![Before: registration offered to a sign-in through Tor](../screenshots/09-tor-user2.png)
![After: sign-in blocked](../screenshots/17-tor-blocked.png)
![Sign-in log showing CA04 not satisfied](../screenshots/17b-ca04-log.png)

### Finding 4: A Global Administrator is exempt from the legacy authentication block

**Risk:** High. **Status:** Open.

**What was found.** One account was individually excluded from both enabled policies. It belongs to an active Global Administrator.

**Why it matters.** Older sign-in protocols cannot ask for MFA. The account with the most power is therefore missing a protection that other users have.

**Recommendation.** Check the sign-in logs for legacy authentication by this account, then remove the exclusion. Use the dedicated emergency account group as the only exclusion.

### Finding 5: MFA registration could be reached with only a password

**Risk:** Medium. **Status:** Fixed for the test group.

**What was found.** A password-only sign-in through Tor reached the screen for registering a new MFA method. Registration was not completed, so this shows exposure, not a successful takeover.

**Why it matters.** If registration succeeded, an attacker could add their own phone to the account and keep access after a password reset.

**What was done.** `CA06-Protect-MFA-Registration` blocks registration from outside the allowed countries. In testing, CA04 stopped the risky sign-in before CA06 was needed, so CA06 is a second layer for foreign sign-ins that are not flagged as risky. Its block was confirmed with the What If tool only.

**Recommendation.** Extend CA06 to all users, and use a Temporary Access Pass to register new staff.

![What If result for the registration action](../screenshots/16a-ca06-what-if.png)

### Finding 6: Impersonation protection was off

**Risk:** Medium. **Status:** Fixed for the test users.

| Setting | Before | After |
|---|---|---|
| Phishing threshold | 1 (Standard) | 2 (Aggressive) |
| User impersonation protection | Off | On, quarantine |
| Mailbox intelligence protection | Off | On, quarantine |
| Own-domain impersonation protection | Not recorded | On, quarantine |

**A mistake caught by testing.** After the policy was first saved, two protections were on but their action was `NoAction`, so a detected message would still have been delivered. A PowerShell check found this, and both were changed to quarantine.

**Recommendation.** Apply the policy to all users, and let only administrators release quarantined impersonation messages.

![First version: two actions set to NoAction](../screenshots/26a-antiphish-noaction.png)
![Corrected version](../screenshots/26b-antiphish-fixed.png)

### Finding 7: Users could click through Safe Links warnings

**Risk:** Medium. **Status:** Fixed for the test users.

**What was found.** Built-in Safe Links protection was on, but users could ignore a warning and open the link anyway.

**What was done.** A new policy removes that option. A test email then showed that links were not being rewritten, because the policy was set to check them only when clicked. This was corrected, and the next email contained a rewritten `safelinks.protection.outlook.com` address.

Safe Attachments was already set to **Block**. This was verified and is not claimed as an improvement.

**Recommendation.** Apply the policy to all users.

![Before: URL rewriting disabled](../screenshots/27c-url-rewrite-disabled.png)
![After: link rewritten by Safe Links](../screenshots/27-safe-links-test.png)

### Finding 8: Authenticator was disabled while text codes were offered

**Risk:** Medium. **Status:** Partly fixed.

**What was found.** Microsoft Authenticator was disabled in the authentication methods policy. SMS was also disabled there, yet a new user was still offered a text code. The likely cause is that older MFA or password reset settings still apply, but this was not confirmed.

**Why it matters.** Text codes can be intercepted or phished more easily than an authenticator app or passkey.

**What was done.** Authenticator was enabled for the test group.

**Recommendation.** Finish moving to the authentication methods policy, enable Authenticator for everyone, and retire text codes.

## 4. Incident walkthrough: sign-in from an anonymous network

This exercise treated a simulated Tor sign-in as a real alert.

| Time (30 December) | Event |
|---|---|
| 12:55 AM | High-risk sign-in to `test.user2` from an anonymous IP address in the United States |
| 1:01 AM | Further sign-ins, now from Austria |
| 1:05 to 1:10 AM | Further sign-ins, now from the Netherlands |
| 1:39 AM | Account confirmed as compromised. User risk raised from medium to high |
| By 2:27 AM | Password reset by an administrator. Risk state: **remediated** |

**Analysis.** The password was correct, the network was anonymous, and the location changed between three countries within 15 minutes. No MFA stood in the way. The account was treated as compromised.

**A second account, a different decision.** `test.user1` also signed in through Tor, but passed MFA. Seven of its detections were remediated automatically. The rest were confirmed as the author's own test and dismissed, with no password reset.

**An alert that was easy to miss.** `test.user1` also had a low-risk detection for a suspicious authenticator approval. The portal view was filtered to medium and high, so it only appeared in the PowerShell export. In a real case, it could point to a user being tricked into approving an attacker's request.

![Risk detections](../screenshots/11-risk-detections.png)
![Account confirmed as compromised](../screenshots/13-user2-compromised.png)
![Final risk states](../screenshots/14b-all-risk-cleared.png)

## 5. Phishing simulation

A built-in credential harvest simulation was sent to the three test accounts. It used an HR vacation message with a DocuSign-style button.

| Account | Scripted behaviour | Recorded result |
|---|---|---|
| `test.user1` | Clicked and entered a made-up password | Compromised, two training courses assigned |
| `test.user2` | Reported the email | Reported |
| `test.admin` | Ignored it | No action |

**Warning signs in the email:** an unrelated sender domain, an unfilled `[Department]` field, the wrong year, and a vacation subject with a non-disclosure agreement in the body.

The author played all three roles, so this shows that the process works. It does not measure how real staff would behave. Results were recorded while the simulation was still running.

![Simulated phishing email, sent by Microsoft Attack Simulation Training](../screenshots/29-phishing-email.png)
![Simulation results](../screenshots/31-simulation-results.png)

## 6. Before and after

| Measure | Before | After |
|---|---|---|
| Enforced MFA for the test group | No | Yes |
| Enforced response to risky sign-ins | No | Yes, test group |
| Protected MFA registration | No | Yes, test group |
| Impersonation protection | Off | On, test users |
| Safe Links click-through | Allowed | Not allowed, test users |
| Just-in-time admin access | Not demonstrated | Demonstrated with one role |
| Secure Score | 40.1% (109.07 of 272) | 40.1% (109.08 of 272) |

**Why Secure Score did not move.** It measures the whole tenant, while the new policies cover three accounts. It can also take time to update.

### Conditional Access policies built

| Policy | Purpose | State |
|---|---|---|
| CA01 | Require MFA | Enforced |
| CA02 | Block sign-ins from outside allowed countries | Report-only |
| CA03 | Require a compliant device | Report-only |
| CA04 | Require fresh MFA for medium and high-risk sign-ins | Enforced |
| CA05 | Require risk remediation for high-risk users | Report-only |
| CA06 | Block MFA registration from outside allowed countries | Enforced |

## 7. MITRE ATT&CK mapping

| Technique | ID | Related control |
|---|---|---|
| Valid Accounts: Cloud Accounts | T1078.004 | CA01, CA04, PIM |
| Brute Force | T1110 | CA01, legacy authentication block |
| Proxy: Multi-hop Proxy | T1090.003 | ID Protection, CA04 |
| Account Manipulation: Device Registration | T1098.005 | CA06 |
| Phishing: Spearphishing Link | T1566.002 | Safe Links, anti-phishing, simulation |

## 8. Limitations

- New policies apply only to three test accounts.
- CA02, CA03 and CA05 were not enforced. CA03 would block the test users, because their devices are not enrolled for compliance.
- CA06 was confirmed to block with What If, not in a live sign-in.
- Impersonation protection was configured, but no test message triggered it.
- Safe Links was shown rewriting links and allowing a safe one. Blocking a dangerous link was not tested.
- Phishing simulation behaviour was scripted by the author.

## 9. Recommendations in priority order

1. Reduce the number of Global Administrators to fewer than five, and use PIM for the rest.
2. Remove the Global Administrator exemption from the legacy authentication block.
3. Require MFA for all administrators, then all users, with a report-only period first.
4. Extend the risky sign-in and MFA registration policies (CA04, CA06) to all users.
5. Apply the anti-phishing and Safe Links policies to all users.
6. Finish the move to the authentication methods policy and retire text codes.
7. Run a phishing simulation with real users, with the owner's approval, to get a true baseline.
