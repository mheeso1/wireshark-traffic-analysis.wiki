Welcome to the wireshark-traffic-analysis wiki!


Network Traffic Analysis with Wireshark: A Beginner’s Guide to Cybersecurity

Introduction

In today’s digital world, network security plays a critical role in protecting systems, applications, and sensitive information. Every time we visit a website, send an email, or connect to an online service, our devices exchange data across a network.

But how can we understand what is actually happening behind the scenes?

One answer is network traffic analysis. By examining network packets, security analysts can understand communication between devices, troubleshoot network problems, and identify potentially suspicious activity.

In this blog post, we will explore how Wireshark works, why network traffic analysis matters, and how beginners can use it to develop practical cybersecurity skills.

What Is Wireshark?

Wireshark is an open-source network protocol analyzer that allows users to capture and inspect network traffic.

It provides detailed information about packets, including source and destination addresses, protocols, timestamps, packet sizes, and decoded protocol fields.

Wireshark is widely used by network administrators, cybersecurity professionals, incident responders, and students who want to understand how networks operate.

Some common use cases include:

* Analyzing network communication.
* Troubleshooting connectivity issues.
* Investigating unusual traffic patterns.
* Understanding protocols such as DNS, TCP, HTTP, and TLS.
* Supporting defensive security investigations.

Understanding Network Packets

When devices communicate over a network, data is transmitted in structured units called packets.

A packet may contain information about where the data comes from, where it is going, which protocol is being used, and what data is being transmitted.

In Wireshark, the packet list typically displays the following information:

* Time: When the packet was captured.
* Source: The originating address.
* Destination: The receiving address.
* Protocol: The protocol identified by Wireshark.
* Length: The packet size.
* Info: A short description of the packet.

By inspecting these fields, analysts can begin to understand the communication taking place between systems.

However, a packet capture only shows what was visible at the capture point. Missing packets, encryption, and limited network visibility can affect the analysis.

Analyzing DNS Traffic

The Domain Name System (DNS) translates domain names into information that computers use to locate services.

For example, when a user visits a website, their device may send a DNS query to resolve the website’s domain name.

In Wireshark, the following display filter can be used to focus on DNS traffic:

dns

To display DNS queries only, use:

dns.flags.response == 0

To display DNS responses, use:

dns.flags.response == 1

During an investigation, analysts can examine queried domain names, record types, response codes, and query frequency.

Repeated DNS requests or unusual domain names may deserve further investigation. However, these patterns can also result from ordinary application behavior, configuration problems, or failed connections.

The key lesson is that unusual DNS traffic is an indicator to investigate, not automatic proof of an attack.

Understanding the TCP Three-Way Handshake

The Transmission Control Protocol (TCP) establishes reliable connections using a process known as the three-way handshake.

The process consists of three steps:

1. SYN: The client requests to establish a connection.
2. SYN-ACK: The server acknowledges the request and responds.
3. ACK: The client acknowledges the server’s response.

This exchange helps establish a TCP connection before application data is transferred.

Wireshark can help identify these packets with display filters such as:

tcp.flags.syn == 1 && tcp.flags.ack == 0

This filter displays TCP packets with the SYN flag set and the ACK flag unset, which commonly identifies initial connection requests.

Analysts can use this information to investigate connection failures, repeated connection attempts, and unusual patterns.

Nevertheless, an incomplete handshake does not automatically indicate malicious activity. Packet loss, firewalls, routing problems, and capture limitations can produce similar observations.

HTTP vs. HTTPS: What Can Analysts See?

HTTP and HTTPS are commonly used for communication between web browsers and web servers.

HTTP traffic without encryption may expose information such as request paths, headers, and application data to someone who can capture the relevant traffic.

HTTPS uses TLS to protect application data during transmission.

When inspecting HTTPS traffic in Wireshark, analysts can often observe network endpoints, timing, packet sizes, and some TLS handshake metadata. The actual HTTP requests and responses are normally encrypted in a passive capture.

This distinction is important because encrypted traffic is a normal part of modern internet security.

Security analysts should focus on the information that is legitimately observable and avoid assuming that encryption itself is suspicious.

Identifying Potentially Suspicious Traffic

One of the most important skills in cybersecurity is distinguishing normal network behavior from activity that requires further investigation.

Examples of patterns that may deserve attention include:

* Repeated connection attempts to an unavailable service.
* Unexpected bursts of network traffic.
* Frequent DNS failures.
* Unusual communication between systems.
* Repeated TCP retransmissions or resets.
* Traffic that differs significantly from an established baseline.

These patterns can have many explanations, including application errors, network congestion, misconfiguration, or security incidents.

A reliable investigation should therefore follow a structured process:

1. Identify the relevant hosts and time range.
2. Apply appropriate Wireshark display filters.
3. Record the packets and fields supporting the observation.
4. Compare the activity with expected network behavior.
5. Check alternative explanations.
6. Document the findings and recommend further investigation if necessary.

This evidence-based approach helps reduce false positives and improves the quality of security analysis.

Practical Example: Investigating Repeated DNS Queries

Imagine that a workstation sends repeated DNS queries for the same domain within a short period.

An analyst might initially wonder whether this behavior is suspicious.

The investigation could include the following steps:

Step 1: Filter DNS traffic

Apply the dns display filter in Wireshark.

Step 2: Examine the queries

Inspect the queried domain names, timestamps, record types, and response codes.

Step 3: Look for patterns

Determine whether the requests occur at regular intervals, follow failed responses, or involve multiple different domain names.

Step 4: Consider alternative explanations

The behavior might be caused by application retries, an unavailable service, a misconfigured DNS resolver, or an automated process.

Step 5: Document the result

Record the observations, supporting packet numbers, possible explanations, and any additional evidence needed.

The correct conclusion should reflect the available evidence. Without further indicators, repeated DNS queries alone are not enough to establish that a system has been compromised.

Why Network Traffic Analysis Matters

Network traffic analysis is an important component of defensive cybersecurity because it provides visibility into communication between systems.

It can support troubleshooting, incident response, threat hunting, and the investigation of unexpected network behavior.

Learning Wireshark also helps beginners develop a stronger understanding of networking fundamentals, including IP addressing, ports, TCP connections, DNS resolution, and encrypted communication.

These skills provide a useful foundation for further study in Security Operations Centers (SOCs), incident response, and network security.

Conclusion

Wireshark is a valuable tool for understanding network communication and investigating potential security issues.

By learning how to analyze DNS queries, recognize TCP handshakes, distinguish HTTP from HTTPS, and evaluate unusual traffic patterns, beginners can develop practical skills that are relevant to real-world defensive security work.

The most important principle is to remain systematic and evidence-based: observe the traffic, validate the findings, consider alternative explanations, and document conclusions clearly.

This project provides a starting point for further experiments with authorized packet captures and increasingly advanced network analysis techniques.

References

* [Wireshark Official Website](https://www.wireshark.org/)
* [Wireshark User’s Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
* [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)
* [RFC 1035 — Domain Names](https://www.rfc-editor.org/rfc/rfc1035)
* [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
* [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)

⸻

Author: [Your GitHub Username]
Project: Wireshark Traffic Analysis
Focus: Network Security, Packet Analysis, and Blue Team Fundamentals
