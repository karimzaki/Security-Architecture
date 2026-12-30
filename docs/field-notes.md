# Field notes: 15 lessons for Microsoft security teams

Each lesson has the problem, the cause and what to do, with a link to the full guide. The examples are general. They do not describe a specific organization.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| Conditional Access | Rules in Entra ID that decide who can sign in, from where and with what proof |
| Smart Lockout | Entra ID stops sign-ins for a short time after many wrong passwords |
| OAuth | A standard that lets applications access data without a password |
| WAF | Well-Architected Framework: how to judge the design of a system |
| CAF | Cloud Adoption Framework: how to plan and run cloud adoption |
| MCSB | Microsoft cloud security benchmark: a list of recommended controls |

</details>

| # | Lesson |
|---|---|
| 1 | [The password reset that does not reach the cloud](#1-the-password-reset-that-does-not-reach-the-cloud) |
| 2 | [The sign-in rule that is on and does nothing](#2-the-sign-in-rule-that-is-on-and-does-nothing) |
| 3 | [The confidential file that loses its label](#3-the-confidential-file-that-loses-its-label) |
| 4 | [The small word that floods the team with alerts](#4-the-small-word-that-floods-the-team-with-alerts) |
| 5 | [The rule that creates more work than the attacker](#5-the-rule-that-creates-more-work-than-the-attacker) |
| 6 | [The user at home who appears to be in another country](#6-the-user-at-home-who-appears-to-be-in-another-country) |
| 7 | [The danger is not always in the alert](#7-the-danger-is-not-always-in-the-alert) |
| 8 | [The alert name that points to the wrong attack](#8-the-alert-name-that-points-to-the-wrong-attack) |
| 9 | [Many settings and one broken application](#9-many-settings-and-one-broken-application) |
| 10 | [One new certificate, six places to check](#10-one-new-certificate-six-places-to-check) |
| 11 | [The best technology is not always the right choice](#11-the-best-technology-is-not-always-the-right-choice) |
| 12 | [Five frameworks, five questions](#12-five-frameworks-five-questions) |
| 13 | [Partner users who are not treated as guests](#13-partner-users-who-are-not-treated-as-guests) |
| 14 | [The program with administrator rights](#14-the-program-with-administrator-rights) |
| 15 | [Save on logs without losing sight](#15-save-on-logs-without-losing-sight) |

## 1. The password reset that does not reach the cloud

<img src="../visuals/01-password-reset.png" alt="The password reset that does not reach the cloud" width="480">

An attacker tries passwords against a user. An administrator resets the password in Active Directory and selects *User must change password at next logon*. The old password can still work in Microsoft 365.

Active Directory treats that reset as temporary. By default it is not copied to the cloud for an existing user.

After a reset, check the password date in Entra ID. The reset is finished when that date is new.

[Read the full guide](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/hybrid-identity/README.md)

## 2. The sign-in rule that is on and does nothing

<img src="../visuals/02-policy-matches-nothing.png" alt="The sign-in rule that is on and does nothing" width="480">

A Conditional Access rule can show *On* in the portal and never match a sign-in.

A condition is empty, or two conditions contradict each other.

Do not trust the switch. Open a real sign-in and check that the rule appears there.

[Read the full guide](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/conditional-access/traps.md)

## 3. The confidential file that loses its label

<img src="../visuals/03-label-loss.png" alt="The confidential file that loses its label" width="480">

A user saves a labeled spreadsheet as CSV. This is a normal daily action, not an attack. The new file has all the data, but no label and no encryption. Rules that look for the label ignore it.

A CSV file cannot store a label.

Check the content of the file too, not only its label.

[Read the full guide](https://github.com/karimzaki/Microsoft-Purview/blob/main/docs/label-loss-gap.md)

## 4. The small word that floods the team with alerts

<img src="../visuals/04-or-and.png" alt="The small word that floods the team with alerts" width="480">

A data loss rule should find *large files with sensitive content*. Written with OR, it matches every large file, whatever is inside.

The two conditions need AND.

Read the rule aloud. Then test it with one file that must not match.

[Read the full guide](https://github.com/karimzaki/Microsoft-Purview/blob/main/dlp/README.md)

## 5. The rule that creates more work than the attacker

<img src="../visuals/05-noisy-rule.png" alt="The rule that creates more work than the attacker" width="480">

A rule runs every hour and looks back seven days. One event can then create up to 168 alerts.

The rule counts old events again. Sometimes another product also sends the same alert.

Before you change the numbers in a rule, check for repeated and duplicate alerts.

[Read the full guide](https://github.com/karimzaki/Microsoft-Sentinel/blob/main/analytics-rules/README.md)

## 6. The user at home who appears to be in another country

<img src="../visuals/06-home-network.png" alt="The user at home who appears to be in another country" width="480">

A sign-in comes from a foreign address, but the user is at home on a company laptop.

A home router with a VPN or proxy can send traffic abroad. Test it: use mobile data, then the home Wi-Fi. If the foreign address appears only at home, the network is the cause.

Change one thing at a time. A simple test can answer what hours of log reading cannot.

[Read the full guide](https://github.com/karimzaki/isoc/blob/main/case-studies/home-network-foreign-egress.md)

## 7. The danger is not always in the alert

<img src="../visuals/07-hidden-tool.png" alt="The danger is not always in the alert" width="480">

Defender blocks a phishing file. The same timeline shows a remote access program that nobody approved, and there is no alert for it.

Many remote access programs are legal software, so security tools may stay silent.

Read everything around the alert, not only the alert.

[Read the full guide](https://github.com/karimzaki/isoc/blob/main/case-studies/unauthorized-remote-access-tool.md)

## 8. The alert name that points to the wrong attack

<img src="../visuals/08-wrong-title.png" alt="The alert name that points to the wrong attack" width="480">

An alert has the name of a famous software weakness, but the logs show a password attack against many users.

The rule only compares addresses with a list. Its name describes something else.

Read the query before you believe the title. Then ask: who else?

[Read the full guide](https://github.com/karimzaki/isoc/blob/main/case-studies/spray-mislabelled-as-exploit.md)

## 9. Many settings and one broken application

<img src="../visuals/09-settings-by-risk.png" alt="Many settings and one broken application" width="480">

You put every recommended Windows setting in one policy. An application stops, and nobody knows which setting caused it.

Settings are often listed by product, not by the problem they can cause.

Group settings by what can break. Test the risky groups last and separately.

[Read the full guide](https://github.com/karimzaki/Microsoft-Intune/blob/main/security-baselines/README.md)

## 10. One new certificate, six places to check

<img src="../visuals/10-certificate.png" alt="One new certificate, six places to check" width="480">

You renew an Exchange certificate. Days later, mailbox moves return *Access denied*, although the connection test passes.

Web site, mail service, move service, connector, OAuth and firewall each have their own setting.

Write the list of services before you renew. Check each one on the same day.

[Read the full guide](https://github.com/karimzaki/exchangeonline/blob/main/docs/hybrid-certificate-renewal.md)

## 11. The best technology is not always the right choice

<img src="../visuals/11-remote-access.png" alt="The best technology is not always the right choice" width="480">

Azure Virtual Desktop is a strong design for personal computers. If the applications and data are still in the office, it can be slow and expensive.

A design must fit the applications, licenses and team that exist today.

Choose what fits now. Write down when you will review it.

[Read the full guide](https://github.com/karimzaki/Security-Architecture/blob/main/designs/remote-access-for-unmanaged-devices.md)

## 12. Five frameworks, five questions

<img src="../visuals/12-frameworks.png" alt="Five frameworks, five questions" width="480">

CAF, WAF, Zero Trust, MCSB and ISO 27001 seem to overlap. Teams start long discussions about which one to follow.

Each one answers a different question: who and when, is the design good, what do we trust, which control, can we prove it.

Use them in order. Do not choose one.

[Read the full guide](https://github.com/karimzaki/Security-Architecture/blob/main/docs/framework-model.md)

## 13. Partner users who are not treated as guests

Two organizations connect their directories. Users of one appear in the other, but the sign-in rules for guests do not apply to them.

Cross-tenant synchronization can create them as *Member*, not as *Guest*.

Test your guest rules with a real partner account.

[Read the full guide](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/hybrid-identity/cross-tenant-access.md)

## 14. The program with administrator rights

A service account belongs to a program, not a person. If it has the Global Administrator role, that program can change everything in Microsoft 365.

The highest role is the quickest way to make something work.

Give each program its own identity with only the permissions it needs.

[Read the full guide](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/privileged-access/README.md)

## 15. Save on logs without losing sight

Logs cost money, so teams remove the largest ones. A rule or search that needs them then returns nothing, without an error.

An empty result can mean *no data*, not *no attack*.

Before you reduce a log, list every rule and search that uses it. Filter out the noise and keep the part they need.

[Read the full guide](https://github.com/karimzaki/Microsoft-Sentinel/blob/main/cost-optimization/README.md)

## Corrections

Microsoft products change. If something here is out of date, open an issue with a link to the documentation and I will correct it.

[Repository home](../README.md)
