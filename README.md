# Man-in-the-Middle (MITM) Attack Investigation

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [MITM Attack Concepts & Indicators](#2-mitm-attack-concepts--indicators)
3. [ARP Spoofing & Cache Poisoning Investigation](#3-arp-spoofing--cache-poisoning-investigation)
4. [DNS Spoofing & Traffic Redirection](#4-dns-spoofing--traffic-redirection)
5. [SSL Stripping & Credential Exposure](#5-ssl-stripping--credential-exposure)
6. [Tools & Technologies Used](#6-tools--technologies-used)
7. [Conclusion](#7-conclusion)

## 1. Project Overview

This project documents a hands-on **Man-in-the-Middle (MITM) attack investigation** conducted through TryHackMe, using Wireshark to analyse network packet captures (PCAPs).

A Man-in-the-Middle attack occurs when an attacker intercepts communications between two parties, potentially monitoring or manipulating the exchanged data without their knowledge.

The investigation focused on identifying three MITM attack techniques:

- ARP Spoofing and Cache Poisoning
- DNS Spoofing and Traffic Redirection
- SSL Stripping and Credential Exposure

The objective was to examine network traffic, identify suspicious communication patterns, analyse attack indicators and understand how intercepted traffic can expose sensitive information.

## 2. MITM Attack Concepts & Indicators

The investigation covered three major attack techniques:

| Attack Technique | Description | Key Indicators |
|---|---|---|
| ARP Spoofing | Forged ARP replies manipulate IP-to-MAC address mappings to redirect network traffic. | Duplicate IP-to-MAC mappings and suspicious ARP replies. |
| DNS Spoofing | Forged DNS responses redirect users from legitimate domains to attacker-controlled destinations. | Unexpected DNS response sources and suspicious A-record addresses. |
| SSL Stripping | An attacker downgrades secure HTTPS communication to unencrypted HTTP. | Unexpected HTTP traffic and exposed application data. |

## 3. ARP Spoofing & Cache Poisoning Investigation

Wireshark was used to examine ARP traffic and identify suspicious replies attempting to impersonate the legitimate network gateway.

**Investigation Findings:**

- Identified the legitimate gateway MAC address: `02:aa:bb:cc:00:01`.
- Identified the attacker's impersonating MAC address: `02:fe:fe:fe:55:55`.
- Detected 2 gratuitous ARP replies.
- Identified 14 spoofed ARP packets originating from the attacker.
- Observed suspicious IP-to-MAC address associations consistent with ARP cache poisoning.

## 4. DNS Spoofing & Traffic Redirection

DNS traffic was examined to identify unauthorised responses attempting to redirect requests for `corp-login.acme-corp.local`.

**Investigation Findings:**

- Analysed 211 DNS responses associated with the target domain.
- Identified responses originating from unauthorised resolver IP addresses, excluding the legitimate resolver `8.8.8.8`.
- Discovered a suspicious DNS response containing the A-record address `192.168.10.55`.
- Identified the address as the suspected attacker-controlled redirection destination.

## 5. SSL Stripping & Credential Exposure

HTTP traffic was investigated to identify possible encryption downgrades and sensitive information transmitted over unencrypted connections.

**Investigation Findings:**

- Identified HTTP POST requests directed to the suspected attacker host `192.168.10.55`.
- Followed and reconstructed the underlying TCP stream using Wireshark.
- Examined the HTTP request data and identified credentials transmitted in plaintext.
- Confirmed that the intercepted application data exposed sensitive authentication information.

This demonstrated the security risk associated with SSL stripping and the absence of enforced HTTPS communication.

## 6. Tools & Technologies Used

**Primary Tool:**
- Wireshark – Packet capture analysis, protocol filtering, TCP stream reconstruction and network traffic investigation.

**Display Filters Used:**

| Display Filter | Purpose |
|---|---|
| `arp.opcode == 2` | Identifies ARP reply packets. |
| `arp.isgratuitous` | Filters gratuitous ARP announcements. |
| `dns.flags.response == 1 && dns.qry == "..."` | Identifies DNS responses associated with a specified query. |
| `http && ip.src == ... && ip.dst == ...` | Filters HTTP traffic between specified source and destination IP addresses. |

## 7. Conclusion

This investigation demonstrated how MITM attacks can compromise network communications through ARP cache poisoning, DNS spoofing and SSL stripping.

By analysing PCAP data with Wireshark, I identified suspicious ARP activity, unauthorised DNS responses, traffic redirection and plaintext credential exposure.

The investigation reinforced the importance of:

- Dynamic ARP Inspection (DAI) to help prevent ARP spoofing.
- DNSSEC to support DNS response authenticity and integrity.
- HTTPS enforcement and HTTP Strict Transport Security (HSTS).
- Continuous network monitoring and packet-level investigation.

The practical exercise strengthened my understanding of network-based attack techniques, packet analysis and the identification of indicators associated with traffic interception.
