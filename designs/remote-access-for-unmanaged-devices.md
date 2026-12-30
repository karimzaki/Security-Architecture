# Decision: remote access from unmanaged devices

People had to work from home on their own computers. Some needed only email and files. Others needed programs that run on servers inside the office. We compared four ways to do this. This page shows the options, why we selected one, what we accepted as a disadvantage, and what has changed since then.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| MFA | Multifactor authentication: a second proof besides the password |

</details>

<img src="../visuals/11-remote-access.png" alt="Four options and the decision" width="560">

## Context

Staff need to work from personal computers. Enrollment of personal devices is not allowed.

| Group | Needs |
|---|---|
| 1 | Microsoft 365 in a browser |
| 2 | The same, plus a remote desktop to an office computer, file shares and desktop applications that run on-premises |

## Options

| Option | For | Against | Decision |
|---|---|---|---|
| Traditional VPN | Known | Puts an unmanaged device on the network | Rejected |
| Azure Virtual Desktop | Strong isolation, clean design | Applications and data were on-premises, so cost and latency were high | Later, when applications move |
| Entra Private Access | Per-app access, no VPN | At decision time it needed a joined device and a separate license | Not possible then; review now |
| RD Gateway with Entra application proxy | Pre-authentication, uses existing servers and licenses | More servers to harden, session is still a full desktop | **Selected for phase 1** |

### What has changed since

Microsoft now supports Private Access from Entra registered Windows devices, in preview, for private application traffic. It still needs a Private Access or Entra Suite license. A new project should test this option first. I keep the old reasoning here because a decision record should show what was true on the day.

## Design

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

## Tradeoffs accepted

- The user sees company data on a screen we do not manage. A photo is always possible.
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
