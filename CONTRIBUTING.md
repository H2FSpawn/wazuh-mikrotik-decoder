# Contributing

The most useful thing you can add is a sample log line. Without one
there is no way to test whether a new decoder or rule actually matches
what RouterOS sends. Real output from `/log print` or your syslog
receiver beats a description every time. Anonymize IPs and MAC
addresses before pasting.

## What is missing

The obvious gaps right now:

- VPN / IPsec events
- CAPsMAN wireless AP management log messages
- BGP and routing topics
- RouterOS 6.x compatibility testing
- CEF format support (RouterOS 7.18+)

## How to contribute

Fork, make your changes, open a PR. A few things that make reviews
faster: include at least one raw sample log line that your change
matches, add a corresponding rule if you are adding a decoder, and
note the RouterOS version you tested on.

Rule IDs are grouped by topic so that new topics fit without renumbering:

| Range | Topic |
| --- | --- |
| 110001–110099 | Core: firewall, DHCP, system, script |
| 110100–110199 | Wireless / CAPsMAN |
| 110200–110299 | VPN (WireGuard, OpenVPN, IPsec) |
| 110300–118999 | Further topics, one block of 100 each |
| 119000–119999 | Left free for local rules in your own installation |

Check `rules/mikrotik_rules.xml` for the next free ID in a block. Published
IDs are never reused or renumbered, since local overrides refer to them.

Changes should follow the
[coding security guidelines](https://github.com/H2FSpawn/coding-security-guidelines),
in particular the rules on
[logging](https://github.com/H2FSpawn/coding-security-guidelines/blob/main/security-docs/logging-security.md)
and
[personal data](https://github.com/H2FSpawn/coding-security-guidelines/blob/main/security-docs/privacy-gdpr.md):
sample lines carry documentation addresses only, and a rule should alert on
security events rather than record what people do.

## Testing

```bash
/var/ossec/bin/wazuh-logtest
```

Paste a sample log line and check that your decoder fires and
extracts the fields you expect before opening a PR.
