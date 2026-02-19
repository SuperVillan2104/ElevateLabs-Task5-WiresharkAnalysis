# 🦈 Task 5: Network Traffic Analysis with Wireshark

## 📌 Project Overview
**Objective:** To capture and analyze live network traffic, identifying key protocols and understanding packet-level communications.
**Tool Used:** Wireshark (Industry Standard Packet Analyzer).

## ⚙️ Methodology
1. **Live Capture:** Initiated packet sniffing on the active network interface to monitor real-time traffic flow.
2. **Traffic Generation:** Used the Command Line (CLI) to perform a `ping` request to google.com, creating specific ICMP traffic for analysis.
3. **Protocol Filtering:** Applied specific display filters (`icmp`, `dns`, `tcp`) to isolate and examine protocol behaviors.
4. **Data Export:** Documented findings and exported the raw packet data in `.pcap` format for forensic review.

## 📊 Identified Protocols
| Protocol | Description | Port |
| :--- | :--- | :--- |
| **ICMP** | Internet Control Message Protocol - Used for diagnostic and error messages (Ping). | N/A |
| **DNS** | Domain Name System - Translates domain names to IP addresses. | 53 |
| **TCP/TLS** | Transmission Control Protocol / Transport Layer Security - Secured web traffic. | 443 |


## 📂 Deliverables
* `network_analysis.pcap`: Raw packet capture file.
* `1_ICMP_Analysis.png`: Visual proof of Echo Request/Reply analysis.
* `2_DNS_Query_Proof.png`: Identification of local DNS resolution.