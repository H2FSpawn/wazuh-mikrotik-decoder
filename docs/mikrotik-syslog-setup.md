# MikroTik Syslog Setup

This decoder expects syslog in BSD format (RFC 3164), which is what
RouterOS sends by default. Here is how to get the right data flowing.

## RouterOS configuration

Open Winbox and go to System → Logging.

First, create a new logging action under the Actions tab:

| Field | Value |
| --- | --- |
| Name | wazuh |
| Type | remote |
| Remote Address | your Wazuh manager IP |
| Remote Port | 514 |
| Syslog Facility | daemon |
| Remote Log Format | default (RouterOS 7.18+; older: BSD Syslog yes) |

Then add logging rules under the Rules tab, one per topic:

| Topics | Action |
| --- | --- |
| firewall | wazuh |
| dhcp | wazuh |
| system | wazuh |
| script | wazuh |

The same via CLI:

```bash
# RouterOS 7.18 and later (bsd-syslog was replaced by remote-log-format).
# Tested with remote-log-format=default on current RouterOS 7.
/system logging action add name=wazuh target=remote \
  remote=<wazuh-manager-ip> remote-port=514 remote-log-format=default

# RouterOS before 7.18:
# /system logging action add name=wazuh target=remote \
#   remote=<wazuh-manager-ip> remote-port=514 bsd-syslog=yes \
#   syslog-facility=daemon

/system logging add topics=firewall action=wazuh
/system logging add topics=dhcp action=wazuh
/system logging add topics=system action=wazuh
/system logging add topics=script action=wazuh
```

The `script` topic carries messages your own RouterOS scripts write with
`:log` (rules 110008 and 110009).

## Wazuh manager configuration

Add a syslog listener to `/var/ossec/etc/ossec.conf` if you do not
have one already:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>192.168.0.0/16</allowed-ips>
</remote>
```

Restrict `allowed-ips` to your own network. UDP 514 should never be
reachable from the internet.

Restart the manager after any config change:

```bash
systemctl restart wazuh-manager
```

## What the log messages look like

Firewall (rule with log-prefix `drop-wan`):

```text
Mar 16 22:14:05 router firewall,info drop-wan forward: in:ether1 out:bridge, connection-state:new src-mac aa:bb:cc:dd:ee:ff, proto TCP, 192.0.2.4:54312->10.0.10.5:22, len 60
```

RouterOS writes `[log-prefix] <chain>: in:...`. The action of the rule
(drop, accept, reject) is **not** part of the line.

DHCP lease:

```text
Mar 16 22:10:01 router dhcp,info dhcp1 assigned 192.168.10.55 to
aa:bb:cc:dd:ee:ff (mylaptop)
```

System login failure:

```text
Mar 16 22:11:43 router system,error,critical login failure for user admin from 192.0.2.4 via ssh
```

Configuration change by a user:

```text
Mar 16 22:12:10 router system,info filter rule added by tcp-msg(winbox):admin@10.0.40.22/terminal (*1A = /ip firewall filter add ...)
```

## Disabling TCP flag annotations

RouterOS can append TCP flags like (SYN) or (ACK) to firewall log lines:

```text
proto TCP (SYN), 192.0.2.4:54312->10.0.10.5:22
```

This prevents srcip and srcport from being extracted (see Known limitations
in the README). To avoid this, do not add the `tcp-flags` option to your
firewall logging rules. The default RouterOS configuration does not include
them, so no action is needed unless you explicitly enabled them.

The `log-prefix` of a rule has nothing to do with TCP flags. Keep it: rule
110002 needs it to recognise drops (see below).

## Recognising drops: log-prefix convention

Because RouterOS does not log the action, rule 110002 recognises dropped
connections by the log-prefix. Give every drop rule that has logging enabled
a prefix that contains `drop`, for example:

```bash
/ip firewall filter set [find comment="drop all else"] log=yes log-prefix=drop-forward
```

Logged rules with other prefixes or without a prefix match rule 110001.

## Volume and local overrides

Logged firewall rules can produce thousands of events a day. At level 3
(110001) every line becomes an alert in the indexer. If that is too much,
keep the lines in the archive only by lowering the level in a local file.

Keep local rules in a separate file whose name sorts after
`mikrotik_rules.xml` (for example `mikrotik_rules_local.xml`): Wazuh loads
rule files alphabetically, and `overwrite` or `if_sid` only work once the
referenced rule is loaded. Use IDs from 119000 for local rules.

```xml
<group name="mikrotik,local,">
  <!-- Firewall events to the archive only (below log_alert_level 3) -->
  <rule id="110001" level="2" overwrite="yes">
    <decoded_as>mikrotik-firewall</decoded_as>
    <description>MikroTik: Firewall event</description>
    <group>firewall,</group>
  </rule>

  <!-- Example: alert on logins other than the expected admin path.
       Replace user, address and method with your own. -->
  <rule id="119000" level="12">
    <if_sid>110011</if_sid>
    <regex type="pcre2">^(?!.*\buser admin logged in from 10\.0\.40\.22 via winbox\b)</regex>
    <description>MikroTik: Login with unexpected user, source or method</description>
    <group>authentication_success,policy_violation,</group>
  </rule>
</group>
```

## Testing the decoder

The fastest way to verify that a log line matches your decoder:

```bash
/var/ossec/bin/wazuh-logtest
```

Paste a raw log line and check that the decoder name and extracted
fields look right. If the decoder does not fire, the prematch pattern
is usually where to look first.

## Known issues

RouterOS omits the year from BSD syslog timestamps. Wazuh handles
this correctly but may log a parsing warning on first startup. This
is cosmetic and does not affect functionality.

Alert rules 110005 and 110006 (login failures and brute force) may
fire on legitimate automation if you have scripts logging into the
router frequently. Adjust the `<frequency>` and `<timeframe>` values
in the rules file to match your environment.
