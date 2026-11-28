# Network Traffic Analysis

**July 2026 · Network Security and Software · B.S. Cybersecurity**

This portfolio follow-up uses two captures from my coursework to show how a protocol inventory helps narrow a network investigation. The counts below come from an offline review of the capture headers.

## Observations

| Training capture | What the headers show | What I would check next |
| --- | --- | --- |
| Network protocol sample | 89 IPv4 frames. Of those, 87 use UDP and 2 use ICMP. Destination or source ports associated with SNMP and NetBIOS account for most of the UDP traffic. | Check those conversations against the device inventory and expected network management activity. |
| Second training sample | 529 IPv4 frames, all using TCP. The largest named port group is associated with FTP control traffic. | Check whether that service belongs on the network and whether the traffic fits the lab’s expected activity. |

The counts apply to the supplied captures. Port-based labels are starting points for analysis. An expected service inventory, direction of traffic, and application context would help validate the labels and determine which observations need follow-up.

## Analyst workflow

1. Start with the capture’s protocol hierarchy to see what accounts for most of the traffic.
2. Separate the largest groups and check them against the expected devices and services.
3. Document the observations, assumptions, and remaining questions so another analyst can repeat the review.

[Aggregate packet counts](packet-summary.csv) · [Wireshark protocol hierarchy documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChStatHierarchy.html)

