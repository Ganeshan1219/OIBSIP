NETWORK SCANNING AND PORT ANALYSIS REPORT

Internship Organization: OASIS INFOBYTE
Domain: Security Analyst
Project: Basic Network Scanning with Nmap
Intern: Ganeshan B
Date: 27 December 2026

---

1. Introduction

Network scanning is an important activity in cybersecurity. It helps security analysts understand network accessibility, identify ports and examine services running on network systems.

Nmap (Network Mapper) is a widely used tool for network discovery and security auditing.

2. Objective

The main objectives of this project are:

- Understand the fundamentals of network scanning.
- Learn how to use Nmap.
- Perform TCP connect scans.
- Examine selected network ports.
- Understand filtered port states.
- Analyse and document scan results.

3. Tools and Technologies

Tool| Purpose
Android| Operating platform
Termux| Linux terminal environment
Nmap 7.993| Network scanning tool

4. Target Information

- Target hostname: scanme.nmap.org
- Observed IPv4 address: 45.33.32.156
- Scan type: TCP Connect Scan
- Operating environment: Android with Termux

The target is Nmap's authorised practice server.

5. Methodology

Step 1: Nmap Installation

Nmap was installed using the Termux package manager.

Command:

pkg install nmap -y

Installation was verified using:

nmap --version

Step 2: Initial Network Scan

Command:

nmap -sT -sV scanme.nmap.org

Observation:

The initial scan reported that the host seemed down. Nmap did not receive the expected host-discovery response.

Step 3: Scan Without Host Discovery

Command:

nmap -Pn -sT -sV scanme.nmap.org

Observation:

The scan completed in 203.60 seconds. Nmap reported the host as up because host discovery was skipped using the -Pn option.

All 1000 scanned TCP ports were reported as filtered with no response.

Step 4: Selected Port Scanning

Command:

nmap -Pn -sT -sV -p 22,80,443 --reason -oN task1-nmap.txt scanme.nmap.org

Three commonly used TCP ports were examined.

6. Scan Results

Port| Service| State| Reason
22| SSH| Filtered| No response
80| HTTP| Filtered| No response
443| HTTPS| Filtered| No response

Scan duration: 5.28 seconds.

7. Result Analysis

The scan identified all three selected ports as filtered.

A filtered port means Nmap cannot determine whether the port is open or closed because it does not receive a response that allows it to establish the port state.

Possible causes include firewall filtering and network restrictions.

No open ports or service versions were confirmed during this scan.

The host-up status shown by the -Pn scan is an assumption made by Nmap, not independent confirmation that the target responded.

8. Security Recommendations

1. Configure firewall rules properly.
2. Allow only necessary network services.
3. Monitor network traffic regularly.
4. Keep operating systems and software updated.
5. Perform authorised security assessments.
6. Review network access policies periodically.

9. Limitations

- Network filtering prevented definitive port identification.
- Only three selected ports were examined in the focused scan.
- The results represent the network conditions during testing.
- No exploitation or intrusive testing was performed.

10. Conclusion

This project provided practical knowledge of network scanning using Nmap on an Android device.

The exercise demonstrated TCP connect scanning, host-discovery options, selected-port scanning and the interpretation of filtered port states.

It also highlighted the importance of understanding network restrictions when performing cybersecurity assessments.

11. References

- https://nmap.org/
- https://nmap.org/book/man.html
- https://scanme.nmap.org/

---

Prepared by: Ganeshan B
Internship: OASIS INFOBYTE
Track: Security Analyst
