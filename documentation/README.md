# Offline ICMP test evidence

![Snort 3 console showing the offline replay command and ICMP echo request alert](05_icmp_alert.png)

The screenshot shows Snort 3 matching a synthetic IPv4 echo request during an offline replay in a Kali Linux VM. The capture contained two packets and produced one alert: `[1:1000001:1] LAB IPv4 echo request`. This verifies the rule match, not live capture or packet blocking.

See the [verified test and reproduction commands](../README.md#verified-offline-icmp-test) in the main README.
