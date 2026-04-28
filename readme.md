
# Analysis of Defensive Strategies Against Denial of Service (DoS) Attacks

- By **[Trystan Williams](https://github.com/TrysWill)**  
- [B.Sc Computer Networks and Systems Management](https://tus.ie/courses/us827/)  
- Supervisor: Ken Oakley  
- Technological University of the Shannon (TUS)  

![poster](image/readme/1777211374433.png)

## Objectives Acknowledgements

- Conduct research on modern Denial of Service (DoS) defence and attack strategies being deployed
- Categorise and effectively explain important application-layer, network-layer, and cloud-based defensive strategies and mechanisms based on existing research
- Identify a set of defence strategies for detailed analysis and develop a method for comparing and analysing them
- Compare defence strategies by analysing their effectiveness against different DoS attack types
- Summarise recommendations and best practices for businesses to implement proven and scalable defence strategies against Denial-of-Service attacks

## Introduction

DDoS attacks are a growing threat to businesses of all sizes, with attack frequency increasing by 121% in 2025 (Cloudflare, 2026), driven by the rise of IoT botnets and DDoS-as-a-Service platforms. Small and medium-sized businesses are particularly vulnerable, single-point-of failure defences are no longer viable against multi-vector attacks that simultaneously target multiple layers of network infrastructure (Gcore, 2025). This project designs, implements, and evaluates a layered defence-in-depth architecture built entirely from free, open-source tools on a virtualised home lab, demonstrating that effective DDoS protection does not require expensive proprietary solutions.

## Methodology

1. Built a virtualised home lab on Proxmox VE hosting OPNsense, Suricata, CrowdSec,
NGINX/ModSecurity, and Apache across segmented network zones
2. Established a baseline response time of 9.7ms under zero load
3. Each defensive layer was tested independently using a controlled disable/enable approach
4. Simulated attacks launched from a Kali Linux machine across 7 test scenarios:
   - WAF application-layer blocking (SQL injection, XSS, path traversal)
   - Firewall direct access blocking
   - CrowdSec IPS SSH brute force detection
   - Suricata IDS signature detection (Nmap, Nikto)
   - SYN flood with hping3
   - HTTP flood with hping3
   - Slowloris connection exhaustion
5. Metrics recorded per test: response time, HTTP status, packets transmitted, and alerts
generated

![1777210946887](image/FYPPoster-TrystanWilliamsK00328044/1777210946887.png)

## Results & Findings

1. All 7 test scenarios produced expected outcomes across network and application layers
2. WAF blocked 4/5 application-layer attack payloads
3. CrowdSec banned attacker IP after just 6 SSH brute-force events
4. Suricata detected 100% of scanned signatures across `namp` and HTTP scanning scenarios
5. OPNsense reduced 80–90 Mbps flood traffic to ~450 Kbps on the LAN
6. Response time rose from 9.7ms to 24ms under SYN flood, service remained online
7. HTTP flood and Slowloris caused no measurable degradation

### Defensive strategy Selection Matrix

Scores 1–5 across 8 criteria

- 🔵 Network-layer Filtering
- 🟢 IDS/IPS
- 🟠 Reverse Proxy and WAF
- 🔴 Cloud Scrubbing

![1777210367054](image/FYPPoster-TrystanWilliamsK00328044/1777210367054.png)

### Response Time by Scenario (ms)

Mean and Peak, Service stayed online throughout all attacks

### Attack Absorbed by OPNsense (Mbps)

| Test     | Layer Tested              | Attack Type                                | Test Objective                                                                              | Outcome                                                  |
|----------|---------------------------|--------------------------------------------|---------------------------------------------------------------------------------------------|----------------------------------------------------------|
| Baseline | N/A                       | Normal HTTP traffic                        | Establish normal response time under zero load                                              | Mean response time 9.7ms, all requests 200 OK            |
| Test 1   | WAF, Layer 7              | SQL Injection, XSS, sqlmap, path traversal | Evaluate ModSecurity's ability to detect and block common application-layer attack payloads | 4/5 payloads blocked, path traversal returned 404        |
| Test 2   | Firewall, Layer 3/4       | Direct access bypass attempt               | Confirm OPNsense prevents direct access to the webserver bypassing the WAF                  | Connection timed out after 133 seconds                   |
| Test 3   | IPS, Behavioural          | SSH brute force                            | Evaluate CrowdSec's ability<br/>to detect and ban a brute-force source automatically        | Attacker IP banned after 6 failed authentication events  |
| Test 4   | IDS, Signature            | Nmap scan, malicious HTTP                  | Evaluate Suricata's ability to detect known attack signatures                               | 3/3 signatures detected                                  |
| Test 5   | Firewall/Network, Layer 3 | SYN flood                                  | Evaluate service availability under sustained network- layer volumetric attack              | Response time rose to 24ms, service remained available   |
| Test 6   | WAF/Application, Layer 7  | HTTP flood, 105 million packets            | Evaluate service availability under sustained application-layer volumetric attack           | No measurable degradation, service unaffected throughout |
| Test 7   | WAF/Application, Layer 7  | Slowloris connection exhaustion            | Evaluate service availability under slow HTTP connection exhaustion attack                  | No impact, connection count remained at 1 throughout     |

## Technologies Used

- Proxmox VE
- OPNsense
- Suricata
- CrowdSec
- NGINX
- ModSecurity
- Apache
- Kali Linux
- Ubuntu

|                                                                              |                                                                              |                                                                              |
|------------------------------------------------------------------------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| ![1777210629642](image/FYPPoster-TrystanWilliamsK00328044/1777210629642.png) | ![1777210638356](image/FYPPoster-TrystanWilliamsK00328044/1777210638356.png) | ![1777210643501](image/FYPPoster-TrystanWilliamsK00328044/1777210643501.png) |
| ![1777210648096](image/FYPPoster-TrystanWilliamsK00328044/1777210648096.png) | ![1777210654054](image/FYPPoster-TrystanWilliamsK00328044/1777210654054.png) | ![1777210665962](image/FYPPoster-TrystanWilliamsK00328044/1777210665962.png) |
| ![1777210673420](image/FYPPoster-TrystanWilliamsK00328044/1777210673420.png) |                                                                              |                                                                              |
|                                                                              |                                                                              |                                                                              |

## Conclusion

This project successfully demonstrated that a layered, open-source DDoS defence architecture can provide robust protection against both network-layer and application-layer attacks within a virtualised home lab environment. All seven test scenarios passed, with OPNsense absorbing over 99% of volumetric flood traffic before it reached the internal network, and the web service remaining available throughout every attack.

The results confirm that a defence-in-depth approach provides greater resilience than a single defensive tool in isolation. While each layer was evaluated independently, Test 4 demonstrated that two layers simultaneously detected the same threat: Suricata at the network layer and ModSecurity at the application layer, confirming the compounding protective effect of the layered architecture. Each layer compensates for the weaknesses of the others, ensuring that if one layer is bypassed, additional safeguards remain in place. Critically, the entire framework was built using open-source tools, demonstrating a functional, cost-effective alternative to proprietary enterprise DDoS mitigation solutions for small and medium-sized businesses.

## Acknowledgements

I would like to thank my supervisor, Ken Oakley, for his guidance and support throughout this project. I would also like to thank my colleagues at A&R Solutions, whose advice and resources helped me get started during the early stages of implementation. A special thanks also to Paddy and Dylan, who gave me advice in the early stages of the project about open-source IPS and Virtualisation technologies used in this project. Their recommendations on Proxmox and CrowdSec, based on their hands-on experience running home labs, helped me choose tools for my implementation.
