# What I learned: 15 short stories

Each story ends with what I do differently now, and links to the guide with the details.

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

These come from investigations, projects and design reviews. I removed or changed every detail that could identify an organization or a person.

| # | Story |
|---|---|
| 1 | [The password reset that did not reach the cloud](#1-the-password-reset-that-did-not-reach-the-cloud) |
| 2 | [The sign-in rule that was on and did nothing](#2-the-sign-in-rule-that-was-on-and-did-nothing) |
| 3 | [The confidential file that lost its label](#3-the-confidential-file-that-lost-its-label) |
| 4 | [The small word that flooded the team with alerts](#4-the-small-word-that-flooded-the-team-with-alerts) |
| 5 | [The rule that created more work than the attacker](#5-the-rule-that-created-more-work-than-the-attacker) |
| 6 | [The user at home who appeared to be in another country](#6-the-user-at-home-who-appeared-to-be-in-another-country) |
| 7 | [The danger was not in the alert](#7-the-danger-was-not-in-the-alert) |
| 8 | [The alert name that pointed to the wrong attack](#8-the-alert-name-that-pointed-to-the-wrong-attack) |
| 9 | [Thirty-one settings and one broken application](#9-thirty-one-settings-and-one-broken-application) |
| 10 | [One new certificate, six places to check](#10-one-new-certificate-six-places-to-check) |
| 11 | [Why we did not choose the best technology](#11-why-we-did-not-choose-the-best-technology) |
| 12 | [Five frameworks, five questions](#12-five-frameworks-five-questions) |
| 13 | [Partner users who were not treated as guests](#13-partner-users-who-were-not-treated-as-guests) |
| 14 | [The program with administrator rights](#14-the-program-with-administrator-rights) |
| 15 | [The saving that switched off a search](#15-the-saving-that-switched-off-a-search) |

## 1. The password reset that did not reach the cloud

<img src="../visuals/01-password-reset.png" alt="The password reset that did not reach the cloud" width="480">

An attacker was trying passwords against a user. An administrator reset the password in Active Directory and selected *User must change password at next logon*. Hours later, the cloud log showed the attacker using the correct password. Smart Lockout stopped the sign-in, so nobody entered the account.

Active Directory treats that reset as a temporary password. By default it is not copied to the cloud for an existing user. Microsoft 365 kept the old password.

After a reset, check the password date in Entra ID. The case is not finished until that date is new.

[Read the full guide](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/hybrid-identity/README.md)

## 2. The sign-in rule that was on and did nothing

<img src="../visuals/02-policy-matches-nothing.png" alt="The sign-in rule that was on and did nothing" width="480">

A Conditional Access rule was switched on. The portal showed it as *On*, and everyone believed it was working. The sign-in log showed that the rule never matched a sign-in.

The rule had no working condition, so there was nothing for it to match.

Do not trust the switch. Open a real sign-in and check that the rule appears there.

[Read the full guide](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/conditional-access/traps.md)

## 3. The confidential file that lost its label

<img src="../visuals/03-label-loss.png" alt="The confidential file that lost its label" width="480">

A user saves a labeled spreadsheet as CSV. This is a normal daily action, not an attack. The new file has all the data, but no label and no encryption. Rules that look for the label ignore it.

A CSV file cannot store a label.

Check the content of the file too, not only its label.

[Read the full guide](https://github.com/karimzaki/Microsoft-Purview/blob/main/docs/label-loss-gap.md)

## 4. The small word that flooded the team with alerts

<img src="../visuals/04-or-and.png" alt="The small word that flooded the team with alerts" width="480">

A data loss rule should find *large files with sensitive content*. It matched every large file, whatever was inside.

The two conditions were joined with OR. They needed AND.

Read the rule aloud. Then test it with one file that must not match.

[Read the full guide](https://github.com/karimzaki/Microsoft-Purview/blob/main/dlp/README.md)

## 5. The rule that created more work than the attacker

<img src="../visuals/05-noisy-rule.png" alt="The rule that created more work than the attacker" width="480">

A Sentinel rule was built to find password attacks. It created far more incidents than there were attacks.

The rule ran every hour but looked back seven days, so one event could be found up to 168 times. Another product was also already sending the same alerts.

Before you change the numbers in a rule, check for repeated and duplicate alerts.

[Read the full guide](https://github.com/karimzaki/Microsoft-Sentinel/blob/main/analytics-rules/README.md)

## 6. The user at home who appeared to be in another country

<img src="../visuals/06-home-network.png" alt="The user at home who appeared to be in another country" width="480">

An alert showed a successful sign-in from a foreign address. The user was at home, on a company laptop. The same laptop appeared in two countries in the same second. The first theory blamed the DNS service. A test proved that theory wrong.

The phone gave the answer. On mobile data the foreign address disappeared. On the home Wi-Fi it came back. The home network was sending traffic abroad.

Change one thing at a time. A simple test can answer what hours of log reading cannot.

[Read the full guide](https://github.com/karimzaki/isoc)

## 7. The danger was not in the alert

<img src="../visuals/07-hidden-tool.png" alt="The danger was not in the alert" width="480">

Defender blocked three phishing files on an important user's computer. The alert was about those files. The same timeline showed a remote access program with active connections. The user did not know it.

The blocked files were already safe. The program was the real risk, and it had no alert.

Read everything around the alert, not only the alert.

[Read the full guide](https://github.com/karimzaki/isoc)

## 8. The alert name that pointed to the wrong attack

<img src="../visuals/08-wrong-title.png" alt="The alert name that pointed to the wrong attack" width="480">

An incident was named after a famous software weakness. It showed one user. It was a password attack against many users. It had been running for about two weeks, with only a few attempts from each address.

The rule compared addresses with a list. Its name described something else.

Read the query before you believe the title. Then ask: who else?

[Read the full guide](https://github.com/karimzaki/isoc)

## 9. Thirty-one settings and one broken application

<img src="../visuals/09-31-settings.png" alt="Thirty-one settings and one broken application" width="480">

Defender recommended 31 security settings for Windows computers. If all 31 are in one policy and an application stops, nobody knows which setting caused it.

The settings had been listed by product, not by the problem they could cause.

Group settings by what can break. Test the risky groups last and separately.

[Read the full guide](https://github.com/karimzaki/Microsoft-Intune/blob/main/security-baselines/README.md)

## 10. One new certificate, six places to check

<img src="../visuals/10-certificate.png" alt="One new certificate, six places to check" width="480">

An Exchange certificate was renewed. About a week later, mailbox moves returned *Access denied*, although the connection test passed. A valid certificate on the server does not mean that every service uses it.

Web site, mail service, move service, connector, OAuth and firewall each have their own setting.

Write the list of services before you renew. Check each one on the same day.

[Read the full guide](https://github.com/karimzaki/exchangeonline/blob/main/docs/hybrid-certificate-renewal.md)

## 11. Why we did not choose the best technology

<img src="../visuals/11-remote-access.png" alt="Why we did not choose the best technology" width="480">

Staff needed office applications from private computers. Azure Virtual Desktop was the strongest design, but the applications and data were still in the office. The cost was too high for that situation.

We chose Remote Desktop Gateway with Entra sign-in as the first phase, because the servers and licenses already existed.

The right design is the one that fits today. Write down when you will review it.

[Read the full guide](https://github.com/karimzaki/Security-Architecture/blob/main/designs/remote-access-for-unmanaged-devices.md)

## 12. Five frameworks, five questions

<img src="../visuals/12-frameworks.png" alt="Five frameworks, five questions" width="480">

CAF, WAF, Zero Trust, MCSB and ISO 27001 seem to overlap. Teams start long discussions about which one to follow.

Each one answers a different question: who and when, is the design good, what do we trust, which control, can we prove it.

Use them in order. Do not choose one.

[Read the full guide](https://github.com/karimzaki/Security-Architecture/blob/main/docs/framework-model.md)

## 13. Partner users who were not treated as guests

Two organizations connected their directories, so users of one appeared in the other. The sign-in rules for guests did not apply to them.

The connection had created them as *Member*, not as *Guest*.

Test your guest rules with a real partner account.

[Read the full guide](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/hybrid-identity/cross-tenant-access.md)

## 14. The program with administrator rights

A role review found a service account with the Global Administrator role. A service account belongs to a program, not a person. The program could change everything in Microsoft 365.

The highest role was the quickest way to make it work.

Give each program its own identity with only the permissions it needs.

[Read the full guide](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/privileged-access/README.md)

## 15. The saving that switched off a search

One Windows event created a lot of log volume, so it was removed to reduce cost. A search for a serious attack on domain controllers needed that event. It now always returns nothing.

Nobody had listed what depended on the event.

Before you remove a log, find every rule and search that uses it. An empty result can mean *no data*, not *no attack*.

[Read the full guide](https://github.com/karimzaki/Microsoft-Sentinel/blob/main/cost-optimization/README.md)

## Corrections

Microsoft products change. If something here is out of date, open an issue with a link to the documentation and I will correct it.

[Repository home](../README.md)
