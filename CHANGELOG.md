# Changelog

All notable changes to this project will be documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.2.0] - 2026-12-18

### Fixed

- Rule 110002 (dropped connection) never matched: RouterOS does not write the
  rule action into the log line, the format is `[log-prefix] <chain>: in:...`.
  110002 now recognises drops by a log-prefix that contains `drop` and is a
  child of 110001. Sample lines and docs used a format RouterOS does not send
  (`forward: drop in:...`) and were corrected
- Brute force rule 110006 never matched: `same_source_ip` needs `srcip`, but
  login failures were decoded without fields. New decoder
  `mikrotik-login-failure` extracts user, source address and access method;
  rule 110005 uses it and now names user and source in its description
- Docs: the advice to remove `log-prefix` to avoid TCP flag annotations was
  wrong, the prefix is unrelated to flags
- Docs: login failure sample now shows the real topic `system,error,critical`
- Rule 110003 description no longer claims "lease assigned"; it matches all
  DHCP events

### Added

- Decoder `mikrotik-script` for messages of RouterOS scripts (topic `script`)
- Rule 110008: script event; rule 110009: script error or warning (also
  chained from Wazuh rule 1002, which otherwise takes lines with "error")
- Rule 110010: configuration change by a user (changes made by scripts stay
  at 110004)
- Rule 110011: successful login
- Rule 110012: possible SYN flooding
- Docs: log-prefix convention for drops, `script` topic, RouterOS 7.18+
  logging action (`remote-log-format`), local overrides with an example
- Sample lines from current RouterOS 7 output for the new rules; older samples
  whose format is not yet confirmed are marked as such

### Changed

- Rule IDs grouped by topic in blocks of 100 (core 110001–110099, wireless
  110100–110199, VPN 110200–110299), 119000–119999 left for local rules
  (previously "custom rules start at 110011")
- Lint workflow for Markdown and XML on pull requests

## [1.1.0] - 2026-06-14

### Added

- `test-logs/test-logs.txt` — anonymized sample log lines for all supported
  event types, ready to paste into `wazuh-logtest` for verification

### Fixed

- Firewall decoder now extracts `dstip` and `dstport` in addition to `srcip`
  and `srcport`. The `->` separator between source and destination in RouterOS
  firewall logs was previously a blocker (reserved operator in Wazuh's regex
  engine). Resolved by switching to `pcre2` regex type, which supports matching
  the `-` and `>` characters individually via `\p\p`.
- DHCP decoder: client hostname is now stored in `extra_data2` instead of
  `hostname`. The `hostname` field is reserved by Wazuh's pre-decoding phase
  and was being overwritten with the router's hostname, making the field useless.
- Interface-down rule (110007) now uses `if_sid` to chain from the base system
  rule (110004) instead of a standalone `match`. The previous approach did not
  fire reliably because Wazuh stops rule evaluation at the first match.

### Changed

- Firewall decoder uses `type="pcre2"` for the `regex` element
- Rule descriptions for 110001 and 110002 no longer include IP field variables
  in the description text, as fields are not always present (TCP flag events)
- Removed the known limitation about `->` being unescapable — no longer applies

## [1.0.0] - 2026-06-13

### Added

- Initial release
- Firewall decoder: extracts `srcip` and `srcport` via `proto` keyword anchor
- DHCP decoder: extracts assigned IP, MAC address, and client hostname
- System decoder: matches general RouterOS system messages
- Rules 110001–110007: firewall events, DHCP lease, system events, login
  failure, brute force detection, interface down
- `docs/mikrotik-syslog-setup.md`: RouterOS syslog configuration guide
