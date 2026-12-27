Basic Network Scanning with Nmap

OASIS INFOBYTE – Security Analyst Internship

1. Project Overview

This project focuses on basic network scanning using Nmap (Network Mapper) through Termux on an Android smartphone.

Network scanning helps security analysts identify network hosts, examine port states and understand potential network exposure.

2. Objective

- Learn basic Nmap commands.
- Perform TCP connect scanning.
- Identify network port states.
- Understand filtered ports.
- Analyse network scanning results.

3. Tools and Technologies

- Android Smartphone
- Termux Terminal
- Nmap 7.993

4. Target Information

- Hostname: scanme.nmap.org
- IPv4 Address: 45.33.32.156
- Scan Type: TCP Connect Scan
- Environment: Android / Termux

5. Commands Used

Initial Scan:

nmap -sT -sV scanme.nmap.org

Scan with Host Discovery Disabled:

nmap -Pn -sT -sV scanme.nmap.org

Selected Port Scan:

nmap -Pn -sT -sV -p 22,80,443 --reason -oN task1-nmap.txt scanme.nmap.org

6. Scan Results

Port| Service| State
22| SSH| Filtered
80| HTTP| Filtered
443| HTTPS| Filtered

Observed Result: All three selected TCP ports were reported as filtered due to no response.

No open ports or service versions were confirmed.

7. Analysis

A filtered port indicates that Nmap cannot determine whether the port is open or closed because network filtering or another network condition prevents a definitive response.

The scan demonstrated how network filtering can limit the information available during network assessment.

8. Security Recommendations

- Configure firewall rules appropriately.
- Expose only necessary network services.
- Monitor network traffic regularly.
- Keep software and services updated.
- Perform authorised security assessments periodically.

9. Conclusion

This project provided practical experience with Nmap network scanning, TCP connect scans, service detection and port-state analysis.

It also helped demonstrate the importance of understanding filtered ports and interpreting network scan results accurately.

10. References

- https://nmap.org/
- https://nmap.org/book/man.html
- https://scanme.nmap.org/

---

Project: Basic Network Scanning with Nmap
Internship: OASIS INFOBYTE
Domain: Security Analyst
Platform: Android using Termux
