# Remote access from personal computers: how to choose

People want to work from their own computers. Some need only email and files. Others need programs that run on servers inside the office. This page compares four ways to do it, shows when each one fits, and gives a design and tests that you can reuse.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| MFA | Multifactor authentication: a second proof besides the password |

</details>

<img src="../visuals/11-remote-access.png" alt="Four remote access options and when each one fits" width="560">

## Start with the need

| Group | Needs | Usual answer |
|---|---|---|
| 1 | Email, files and Teams | Microsoft 365 in a browser |
| 2 | Programs or files that stay on-premises | One of the four options below |

## Four options

| Option | Good | Limit | Choose it when |
|---|---|---|---|
| Traditional VPN | Well known | Puts a personal computer on the company network | Only for managed devices |
| Azure Virtual Desktop | Strong isolation, clean design | Slow and expensive when applications and data stay on-premises | Applications are in Azure, or move there soon |
| Entra Private Access | Access to one application, no VPN | Needs its own license. Entra registered Windows devices are supported in preview | You want to replace VPN and can test a preview |
| RD Gateway with Entra application proxy | Sign-in check before the connection, uses Windows servers you may already have | More servers to protect, and the user gets a full desktop | Applications must stay on-premises |

The best design is the one that fits your applications, licenses and team today. Write down the reason and the date of the next review.

## Example design: gateway option

```mermaid
flowchart LR
  U[Personal device] --> E[Entra ID: MFA, risk]
  E --> A{Group}
  A -- 1 --> W[Browser only: session control, no download]
  A -- 2 --> P[Application proxy] --> G[RD Gateway] --> D[Assigned office computer]
  W --> M[Microsoft 365]
```

| Layer | Control |
|---|---|
| Identity | MFA, sign-in risk, sign-in frequency on unmanaged devices |
| Session | Browser through Defender for Cloud Apps; rich clients limited or blocked |
| Publishing | Only the gateway is published, with pre-authentication |
| Authorization | One user reaches one computer, not a subnet |
| Desktop session | Clipboard, drive and printer redirection off |
| Network | Deny by default from the gateway segment |
| Detection | Gateway, Windows, Entra and firewall logs on one timeline |

## Disadvantages to accept

- The user sees company data on a screen that you do not manage. A photo is always possible.
- Redirection is off, so some work is slower.
- Two access paths need two support guides.

## Tests

| Test | Expected |
|---|---|
| Group 1 user opens the remote desktop address | Denied |
| Group 2 user connects to another person's computer | Denied |
| Download from SharePoint on a personal device | Blocked |
| High risk sign-in | Blocked or remediated |
| Gateway server unavailable | Documented fallback works |

## Review trigger

Revisit when applications move to the cloud, when licensing changes, or in twelve months.

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Security SE:04, SE:05 and SE:06; Cost Optimization; Reliability |
| Cloud Adoption Framework | Strategy, Plan and Secure |
| Zero Trust | Verify explicitly; least privilege; assume breach |
| Microsoft cloud security benchmark | Network Security (NS), Identity Management (IM), Endpoint Security (ES) |
| ISO/IEC 27001:2022 Annex A | A.6.7, A.8.1, A.8.20 |

## References

- [Private Access on personal devices](https://learn.microsoft.com/entra/global-secure-access/concept-bring-your-own-device)
- [Publish Remote Desktop with application proxy](https://learn.microsoft.com/entra/identity/app-proxy/application-proxy-integrate-with-remote-desktop-services)
- [Azure Virtual Desktop](https://learn.microsoft.com/azure/virtual-desktop/overview)

[Repository home](../README.md)
