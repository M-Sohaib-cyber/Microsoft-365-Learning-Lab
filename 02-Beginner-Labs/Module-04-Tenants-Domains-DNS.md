# Module 04 — Microsoft 365 Tenants, Domains and DNS

## 1. Lab Overview

| Property | Details |
|---|---|
| Lab ID | M365-B04 |
| Date | 10 December 2026 |
| Level | Beginner |
| Environment | Windows 11 and Ankit's CloudLab |
| Lab type | Read-only public DNS investigation and simulated administration |
| Cost | £0 |
| Status | Completed with documented limitations |

This lab explores Microsoft 365 tenant architecture, custom domains, DNS records, email routing, domain verification and DNS troubleshooting.

The practical investigation uses real public DNS records and a simulated Microsoft 365 administration environment.

## 2. Tools and Resources

- Windows 11
- PowerShell 7
- Resolve-DnsName
- Microsoft 365 Admin Center simulator — CloudLab
- Cloudflare public DNS — 1.1.1.1
- Visual Studio Code
- GitHub local repository

## 3. Microsoft 365 Tenant Architecture

A Microsoft 365 tenant is an organisation's logical cloud environment associated with a Microsoft Entra directory.

A tenant contains:

- User accounts and groups
- Administrative roles
- Verified domains
- Subscription entitlements
- Security policies
- Service configurations

A tenant provides an identity and administrative boundary, while subscriptions provide access to licensed products and services.

Multiple verified domains can coexist within a single tenant.

## 4. DNS Record Reference

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| NS | Identifies authoritative nameservers |
| MX | Directs incoming email to mail servers |
| TXT | Stores verification tokens and email authentication policies |
| CNAME | Creates an alias to another DNS name |
| SRV | Identifies service locations, ports, priorities and weights |

## 5. Authoritative Nameserver Investigation

### Command

```powershell
Resolve-DnsName -Name microsoft.com -Type NS -DnsOnly
```

### Observed Results

Four authoritative nameservers were returned:

- ns1-39.azure-dns.com
- ns2-39.azure-dns.net
- ns3-39.azure-dns.org
- ns4-39.azure-dns.info

The results indicate that Microsoft uses Azure DNS for the authoritative DNS hosting of this domain.

Multiple authoritative nameservers provide DNS service redundancy.

![Authoritative nameservers](../Screenshots/02-Beginner-Labs/Module-04/01-Authoritative-Nameservers.png)

## 6. MX Record Investigation

### Command

```powershell
Resolve-DnsName -Name microsoft.com -Type MX -DnsOnly
```

### Observed Results

| Property | Value |
|---|---|
| Domain | microsoft.com |
| Record type | MX |
| Preference | 10 |
| TTL | 1307 seconds |
| Destination | microsoft-com.mail.protection.outlook.com |

The returned destination indicates the use of Microsoft Exchange Online Protection for incoming email routing.

Lower numerical MX preference values indicate higher preference.

![MX record investigation](../Screenshots/02-Beginner-Labs/Module-04/02-Mail-Exchange-Records.png)

## 7. TXT Record Investigation and Troubleshooting

### Initial Query

```powershell
Resolve-DnsName -Name microsoft.com -Type TXT -DnsOnly
```

The query returned a Bad DNS packet error.

![Initial TXT query error](../Screenshots/02-Beginner-Labs/Module-04/03-TXT-Query-Error.png)

### Troubleshooting Test 1 — TCP

```powershell
Resolve-DnsName -Name microsoft.com -Type TXT -DnsOnly -TcpOnly
```

Result: DNS query timed out.

![TCP query timeout](../Screenshots/02-Beginner-Labs/Module-04/04-TXT-TCP-Timeout.png)

### Troubleshooting Test 2 — Alternative DNS Resolver

```powershell
Resolve-DnsName -Name microsoft.com -Type TXT -Server 1.1.1.1 -DnsOnly
```

Result: Bad DNS packet error.

![Alternative resolver error](../Screenshots/02-Beginner-Labs/Module-04/05-TXT-Alternative-Resolver-Error.png)

### Troubleshooting Test 3 — Alternative Domain

```powershell
Resolve-DnsName -Name google.com -Type TXT -DnsOnly
```

Result: Successful retrieval of multiple TXT records, including domain verification tokens.

![Successful TXT query](../Screenshots/02-Beginner-Labs/Module-04/06-TXT-Query-Success.png)

### Troubleshooting Summary

| Test | Result |
|---|---|
| Microsoft TXT — Default resolver | Failed |
| Microsoft TXT — TCP | Timeout |
| Microsoft TXT — Cloudflare | Failed |
| Google TXT — Default resolver | Successful |

### Conclusion

TXT record resolution was successful for an alternative domain. The Microsoft root TXT query failure could be related to response size, DNS handling or network behaviour.

The exact root cause was not established.

No permanent DNS or network configuration changes were made.

## 8. CNAME and Autodiscover Investigation

### Command

```powershell
Resolve-DnsName -Name autodiscover.microsoft.com -Type CNAME -DnsOnly
```

### Observed Results

| Property | Value |
|---|---|
| Record type | CNAME |
| Name | autodiscover.microsoft.com |
| Target | autodiscover.outlook.com |
| TTL | 3600 seconds |

Autodiscover helps supported Outlook clients automatically discover mailbox connection settings.

![Autodiscover CNAME](../Screenshots/02-Beginner-Labs/Module-04/07-CNAME-Autodiscover.png)

## 9. IPv4 Address Investigation

### Command

```powershell
Resolve-DnsName -Name microsoft.com -Type A -DnsOnly
```

### Observed Results

| Property | Value |
|---|---|
| Record type | A |
| IPv4 address | 150.171.109.217 |
| TTL | 1554 seconds |

A records provide IPv4 address resolution independently of MX-based email routing.

![IPv4 address record](../Screenshots/02-Beginner-Labs/Module-04/08-IPv4-Address-Record.png)

## 10. DMARC Policy Investigation

### Command

```powershell
Resolve-DnsName -Name _dmarc.microsoft.com -Type TXT -DnsOnly
```

### Observed Policy Parameters

| Parameter | Value | Purpose |
|---|---|---|
| v | DMARC1 | DMARC version |
| p | reject | Requested rejection of messages failing DMARC |
| pct | 100 | Percentage specified for policy application |
| rua | Published reporting address | Aggregate reporting |
| ruf | Published reporting address | Failure reporting where supported |
| fo | 1 | Failure reporting options |

Microsoft publishes a DMARC rejection policy to help protect its domain against email spoofing.

DMARC evaluates alignment between the visible From domain and successful SPF or DKIM authentication.

![DMARC policy](../Screenshots/02-Beginner-Labs/Module-04/09-DMARC-Security-Policy.png)

## 11. DNS Resolver Comparison

### Commands

```powershell
Resolve-DnsName -Name microsoft.com -Type MX -DnsOnly

Resolve-DnsName -Name microsoft.com -Type MX -Server 1.1.1.1 -DnsOnly
```

### Observed Results

| Property | Default resolver | Cloudflare |
|---|---|---|
| MX destination | microsoft-com.mail.protection.outlook.com | microsoft-com.mail.protection.outlook.com |
| Preference | 10 | 10 |
| TTL | 608 seconds | 3216 seconds |

Both resolvers returned consistent email routing information.

Different TTL values are consistent with DNS resolvers caching records at different times.

![DNS resolver comparison](../Screenshots/02-Beginner-Labs/Module-04/10-DNS-Resolver-Comparison.png)

## 12. Microsoft 365 Domain Management

### Standard Administrative Workflow — Reference Only

1. Sign in to the Microsoft 365 Admin Center using an authorised organisational account.
2. Navigate to Settings → Domains.
3. Select Add domain.
4. Enter the organisation's custom domain.
5. Obtain the Microsoft-generated TXT verification record.
6. Publish the record through the authoritative DNS hosting provider.
7. Verify public DNS visibility.
8. Complete domain verification.
9. Configure the required service records following an approved change plan.
10. Verify domain status and service functionality.

Domain verification does not automatically redirect incoming email.

### Simulator Investigation

The following CloudLab areas were inspected:

- Microsoft 365 Admin Center navigation
- Organisation settings
- Organisation profile
- Entra ID administration link

No functional domain management interface was available. The Entra ID link displayed a simulated placeholder message.

![Simulator limitation](../Screenshots/02-Beginner-Labs/Module-04/11-Simulator-Domain-Management-Limitation.png)

Live domain verification and configuration were not performed.

## 13. Conceptual Email Migration Plan

The following procedure represents a proposed migration workflow, not a completed production migration.

1. Obtain change approval.
2. Verify the custom domain using the supplied TXT record.
3. Prepare destination user accounts according to the migration method.
4. For new cloud-only users, [assign a licence that includes Exchange Online](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/create-user-mailboxes) to start mailbox provisioning. Verify that each mailbox is ready before cutover. For hybrid or staged migrations, follow the licensing and provisioning sequence for the chosen method.
5. Plan the migration of existing mailbox data.
6. Document existing DNS records and prepare a rollback plan.
7. Reduce relevant DNS TTL values sufficiently in advance, where appropriate.
8. Update the MX record during an approved change window.
9. Preserve unrelated website A, AAAA and CNAME records.
10. Test incoming and outgoing email.
11. Monitor service availability and document the results.

## 14. Email Authentication Fundamentals

| Mechanism | Purpose |
|---|---|
| SPF | Authorises sending infrastructure for a domain |
| DKIM | Uses cryptographic signatures to authenticate messages and verify signed content |
| DMARC | Evaluates authentication alignment and publishes handling and reporting policies |

Module 21 is planned to cover detailed email authentication configuration.

## 15. DNS Change Management

### Before the Change

- Obtain authorisation.
- Document or export existing DNS records.
- Assess business and service impact.
- Prepare a rollback procedure.
- Schedule an appropriate change window.
- Communicate potential disruption.

### During the Change

- Modify only approved records.
- Preserve unrelated DNS configurations.
- Verify updated DNS responses.
- Monitor unexpected errors.

### After the Change

- Test affected services.
- Confirm website and email availability.
- Monitor for incidents.
- Perform authorised rollback if necessary.
- Document changes and verification results.

## 16. Practical Results

| Test | Status |
|---|---|
| Authoritative nameserver resolution | Passed |
| MX record resolution | Passed |
| TXT record investigation | Partial — Microsoft root TXT query unresolved |
| CNAME and Autodiscover resolution | Passed |
| IPv4 address resolution | Passed |
| DMARC policy retrieval | Passed |
| DNS resolver comparison | Passed |
| Simulator domain management | Blocked — feature unavailable |

## 17. Security and Operational Considerations

- All public DNS queries were read-only.
- No production DNS records were modified.
- No permanent DNS resolver changes were made.
- No organisational credentials were required.
- No domain or Microsoft 365 subscription was purchased.
- Live administrative changes require appropriate permissions and authorisation.

## 18. Lab Limitations

- No live Microsoft 365 organisational tenant was available.
- Custom domain ownership verification was not performed.
- Live DNS configuration and email migration were not performed.
- The CloudLab domain management interface was unavailable.
- The Microsoft root TXT query failure remains unresolved.
- DNS records and TTL values represent observations made during the lab and may change over time.

## 19. Official References

- [Microsoft Learn — Add a custom domain](https://learn.microsoft.com/en-us/microsoft-365/admin/setup/add-domain)
- [Microsoft Learn — Create DNS records](https://learn.microsoft.com/en-us/microsoft-365/admin/get-help-with-domains/create-dns-records-at-any-dns-hosting-provider)
- [Microsoft Learn — Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname)

## 20. Conclusion

This lab demonstrated practical public DNS investigation, DNS record interpretation, resolver comparison and structured troubleshooting using PowerShell.

The investigation established the relationship between DNS records, Microsoft 365 email routing, Autodiscover and email authentication.

Domain management and email migration procedures were explored conceptually due to the absence of a live organisational tenant and simulator limitations.

**Total expenditure:** £0

---

[Previous — Module 03](Module-03-Licensing.md) · [Project home](../README.md) · [Next — Module 05](Module-05-Admin-Center.md)
