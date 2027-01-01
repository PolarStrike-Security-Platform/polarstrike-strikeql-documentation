---
description: "Ask about IP addresses, and make hashes of values, in StrikeQL with cidrmatch, is_internal_ip, mask_ip, sha256, entropy and more."
tags: [StrikeQL, Functions, Network, Hash]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Network and hash functions

## Addresses

They take an IPv4 or an IPv6 address, also as a text. Of a list, one address that fits is enough.

| Function | What it gives | Example |
| --- | --- | --- |
| `cidrmatch(network, ip)` | True when the address lies in the network. The same as `ip IN 10.0.0.0/8` | `cidrmatch("10.0.0.0/8", src_endpoint.ip)` |
| `is_internal_ip(ip)` | True for private addresses, for the computer itself, and for addresses that are reached without a router | `is_internal_ip(src_endpoint.ip)` |
| `isvalidip(ip)` | True when it is an address | `isvalidip(field)` |
| `isipv6(ip)` | True for an IPv6 address | `isipv6(src_endpoint.ip)` |
| `mask_ip(ip, bits)` | The first address of the network of this size | `mask_ip(src_endpoint.ip, 24)` |
| `ipv4_to_int(ip)` | An IPv4 address as a number | `ipv4_to_int(src_endpoint.ip)` |

{% hint style="info" %}
`NOT is_internal_ip(src_endpoint.ip)` leaves out rows without an address, because the function has no result there.
{% endhint %}

## Hashes

| Function | What it gives |
| --- | --- |
| `sha256(value)`, `sha512(value)` | The hash of the text, in hexadecimal |
| `sha1(value)`, `md5(value)` | The same with the older methods. Use them only to compare with lists that hold such hashes |
| `entropy(value)` | How random the text is, in bits for each byte, from 0 to 8. Names made by a machine and packed data have a high number |

{% hint style="warning" %}
MD5 and SHA-1 protect nothing any more: somebody can make two files with the same hash.
{% endhint %}

## Examples

{% code title="Any Data View | look at three addresses" %}
```strikeql
| makeresults
| eval address = split("10.20.30.40,192.0.2.15,fe80::1", ",")
| mvexpand address
| eval internal = is_internal_ip(address), ipv6 = isipv6(address), network = mask_ip(address, 24)
| fields address, internal, ipv6, network
```
{% endcode %}

{% code title="Windows Data View | sign-ins by network" %}
```strikeql
metadata.event_code = 4624 AND src_endpoint.ip = *
| eval network = mask_ip(src_endpoint.ip, 24)
| stats count, dc(user.name) AS users by network
| sort -count
```
{% endcode %}

{% code title="Windows Data View | the same script on many hosts" %}
```strikeql
metadata.log_source = "Microsoft-Windows-PowerShell/Operational" AND metadata.event_code = 4104
| eval hash = sha256(script.script_content)
| stats count, dc(device.hostname) AS hosts, first(script.script_content) AS script by hash
| sort -hosts
| head 10
```
{% endcode %}

## Next steps

* [Addresses and networks](../syntax/operators.md#addresses-and-networks)
* [iplocation](../commands/iplocation.md)
* [String functions](string.md)
