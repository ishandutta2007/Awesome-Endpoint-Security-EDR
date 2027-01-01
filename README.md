![Awesome Endpoint Security & EDR Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Endpoint Security & EDR

## Top Endpoint Detection & Response (EDR), XDR & DFIR Ecosystem

**Curated Directory of Enterprise SaaS EDR Platforms & Open-Source Endpoint Security Tools**  
*Focused on Endpoint Detection & Response (EDR), Extended Detection & Response (XDR), Behavioral Threat Hunting, eBPF Kernel Telemetry & Live Forensics (DFIR)*  
**Last updated: January 2027**

This repository is a comprehensive, up-to-date guide to **SaaS EDR platforms** and **open-source endpoint security projects** on GitHub. Modern EDR and XDR solutions continuously monitor process trees, network sockets, file integrity, registry/kernel events, and volatile memory artifacts to detect advanced persistent threats (APTs), isolate compromised hosts, and automate incident response.



**Examples** include Elastic Defend, CrowdStrike Falcon, SentinelOne, Microsoft Defender for Endpoint, VMware Carbon Black, Cybereason, Palo Alto Cortex XDR, Sophos Intercept X, Trend Micro Vision One, and Bitdefender GravityZone (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, host-based intrusion detection, live SQL endpoint querying, DFIR artifact collection, and eBPF kernel telemetry — ideal for threat hunters, incident responders, and SOC engineers building transparent, vendor-neutral EDR pipelines.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Endpoint Detection and Response (EDR) market is estimated at **$5.5B–$7.5B+ in 2026–2027** (and over **$20B+** across broader endpoint security), growing at ~18–22% CAGR as enterprises replace legacy antivirus with behavioral XDR telemetry. The commercial SaaS market is **moderately concentrated**, led by hyperscale platform vendors (Microsoft, CrowdStrike, Palo Alto Networks, SentinelOne) capturing the majority of enterprise spend, while open-source alternatives thrive in self-hosted, transparent, and DFIR-focused environments.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Defender for Endpoint](https://microsoft.com)** | Enterprise EDR and XDR suite providing continuous behavioral sensors, automated investigation and remediation (AIR), and threat & vulnerability management. | From $3.00/user/mo (Defender for Business) | 30-day free trial (up to 25 users, full Plan 2 features) | ~$3.1T market cap (~$245B+ rev) |
| **[VMware Carbon Black EDR (Broadcom)](https://broadcom.com)** | Continuous endpoint recording and threat-hunting platform enabling security teams to visualize complete attack chains and isolate compromised endpoints in real time. | From ~$30/endpoint/yr (Standard) | 14-day free trial / guided PoC evaluation | ~$800B+ market cap (~$50B+ rev) |
| **[Palo Alto Cortex XDR](https://paloaltonetworks.com)** | Extended detection and response platform unifying endpoint behavioral monitoring with network firewall and cloud telemetry for root-cause analysis. | From ~$70/endpoint/yr (Cortex XDR Pro) | 30-day free trial (up to 100 endpoints) | ~$120B+ market cap (~$8B+ ARR) |
| **[CrowdStrike Falcon Insight XDR](https://crowdstrike.com)** | Industry-leading cloud-delivered EDR platform capturing continuous endpoint telemetry with AI behavioral analytics, threat graph correlation, and remote host containment. | From $59.99/device/yr (Falcon Go) / $184.99/device/yr (EDR) | 15-day free trial (full Falcon Prevent & Insight capabilities) | ~$85B+ market cap (~$4B+ ARR) |
| **[Elastic Defend (Elastic Security)](https://elastic.co)** | Cloud-native EDR and prevention agent integrated with Elastic Security offering behavioral ransomware protection, memory threat detection, and live OSQuery response. | From ~$95/mo (Elastic Cloud) or ~$4–$5/endpoint/mo | 14-day free Elastic Cloud trial (no CC required); self-hosted Basic tier free forever | ~$10B+ market cap (~$1.4B+ rev) |
| **[SentinelOne Singularity Complete](https://sentinelone.com)** | Autonomous EDR platform featuring Storyline behavioral correlation, real-time threat containment, deep visibility hunting, and automated ransomware rollback. | From $69.99/endpoint/yr (Core) / $179.99/endpoint/yr (Complete) | 14-day free trial via partner/demo environment | ~$8B+ market cap (~$820M+ ARR) |
| **[Trend Micro Vision One (Endpoint Sensor)](https://trendmicro.com)** | Cloud XDR and EDR platform providing continuous activity monitoring, root-cause attack diagramming, and automated endpoint isolation. | From ~$26/endpoint/yr (Endpoint Security Standard) | 30-day free trial (full Vision One XDR console) | ~$7B+ market cap (~$1.8B+ rev) |
| **[Sophos Intercept X Advanced with XDR](https://sophos.com)** | Endpoint detection and response solution combining deep-learning malware prevention, exploit mitigation, and synchronized threat hunting across endpoints and servers. | From ~$28/user/yr (Advanced) / ~$48/user/yr (with XDR) | 30-day free trial (unlimited endpoints, full XDR features) | ~$3.9B+ valuation (~$1.1B+ ARR) |
| **[Bitdefender GravityZone EDR](https://bitdefender.com)** | Cloud-hosted endpoint detection and response platform featuring cross-endpoint attack visualization, sandbox detonation, and guided incident response. | From ~$60–$88/device/yr (Business Security Premium) | 30-day free trial (full GravityZone EDR & Sandbox features) | ~$500M+ est. rev (Private) |
| **[Cybereason Defense Platform](https://cybereason.com)** | Operation-centric EDR and XDR platform correlating low-level endpoint telemetry across enterprise fleets to detect and remediate multi-stage MalOp attacks. | From ~$30/endpoint/yr (Core EDR) | 14-day free PoC trial for qualified organizations | ~$200M+ est. rev (Private) |



## 🔓 Open-Source GitHub Projects

- **[Osquery](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  Foundational open-source endpoint instrumentation agent exposing macOS, Windows, and Linux operating systems as relational SQL tables for real-time threat hunting.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Comprehensive open-source XDR and SIEM platform providing real-time endpoint telemetry, File Integrity Monitoring (FIM), vulnerability detection, and automated active response.

- **[Auditbeat (Elastic Beats)](https://github.com/elastic/beats)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/beats?style=social&color=white)](https://github.com/elastic/beats/stargazers)  
  Lightweight open-source audit shipper collecting Linux audit framework events, file integrity changes, and system metrics for real-time endpoint monitoring.

- **[Sigma](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Generic, vendor-agnostic endpoint and SIEM detection rule format translatable into Wazuh, Elastic, OpenSearch, and Splunk queries.

- **[YARA](https://github.com/VirusTotal/yara)** [![GitHub_Stars](https://img.shields.io/github/stars/VirusTotal/yara?style=social&color=white)](https://github.com/VirusTotal/yara/stargazers)  
  Industry-standard open-source pattern-matching engine enabling EDR agents and incident responders to scan endpoint processes and files for malware signatures.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF-graduated open-source runtime security engine leveraging Linux eBPF and kernel probes to detect anomalous host and container behaviors in real time.

- **[ClamAV](https://github.com/Cisco-Talos/clamav)** [![GitHub_Stars](https://img.shields.io/github/stars/Cisco-Talos/clamav?style=social&color=white)](https://github.com/Cisco-Talos/clamav/stargazers)  
  Open-source signature-based antivirus and malware scanning engine across Linux, Windows, and macOS endpoints.

- **[Fleet (FleetDM)](https://github.com/fleetdm/fleet)** [![GitHub_Stars](https://img.shields.io/github/stars/fleetdm/fleet?style=social&color=white)](https://github.com/fleetdm/fleet/stargazers)  
  Open-source osquery fleet manager and MDM control plane enabling scheduled security queries, live incident response investigations, and automated vulnerability tracking.

- **[Tetragon (Cilium)](https://github.com/cilium/tetragon)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers)  
  Open-source eBPF-based security observability and runtime enforcement tool capable of tracing process lifecycles and synchronously blocking malicious syscalls in the kernel.

- **[GRR Rapid Response](https://github.com/google/grr)** [![GitHub_Stars](https://img.shields.io/github/stars/google/grr?style=social&color=white)](https://github.com/google/grr/stargazers)  
  Open-source incident response framework built for remote live forensics, raw memory/disk artifact triage, and fleet-wide hunting across enterprise endpoints.

- **[OSSEC](https://github.com/ossec/ossec-hids)** [![GitHub_Stars](https://img.shields.io/github/stars/ossec/ossec-hids?style=social&color=white)](https://github.com/ossec/ossec-hids/stargazers)  
  Battle-tested open-source Host-based Intrusion Detection System (HIDS) performing log correlation, integrity checking, rootkit detection, and active host containment.

- **[Volatility 3](https://github.com/volatilityfoundation/volatility3)** [![GitHub_Stars](https://img.shields.io/github/stars/volatilityfoundation/volatility3?style=social&color=white)](https://github.com/volatilityfoundation/volatility3/stargazers)  
  Advanced open-source volatile RAM memory forensics framework to uncover injected code, rootkits, and hidden processes on compromised endpoints.

- **[Tracee (Aqua Security)](https://github.com/aquasecurity/tracee)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/tracee?style=social&color=white)](https://github.com/aquasecurity/tracee/stargazers)  
  Open-source Linux runtime security and forensics tool powered by eBPF to capture system calls, detect behavioral signatures, and extract forensic artifacts.

- **[Velociraptor](https://github.com/Velocidex/velociraptor)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  High-scale open-source endpoint visibility, digital forensics, and incident response (DFIR) platform enabling live VQL threat hunting and artifact collection across thousands of hosts.

- **[TheHive](https://github.com/TheHive-Project/TheHive)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Collaborative open-source SOC case management and alert triage platform tied to endpoint investigations and automated incident response.

- **[Loki (Simple IOC and Incident Response Scanner)](https://github.com/Neo23x0/Loki)** [![GitHub_Stars](https://img.shields.io/github/stars/Neo23x0/Loki?style=social&color=white)](https://github.com/Neo23x0/Loki/stargazers)  
  Open-source endpoint Indicator of Compromise (IoC) scanner combining file name regex, YARA rules, hash checks, and process anomaly detection.

- **[Chainsaw](https://github.com/WithSecureLabs/chainsaw)** [![GitHub_Stars](https://img.shields.io/github/stars/WithSecureLabs/chainsaw?style=social&color=white)](https://github.com/WithSecureLabs/chainsaw/stargazers)  
  Fast open-source forensic hunting and incident response tool written in Rust for rapidly searching Windows Event Logs and MFT artifacts using Sigma and Tau rules.

- **[Hayabusa](https://github.com/Yamato-Security/hayabusa)** [![GitHub_Stars](https://img.shields.io/github/stars/Yamato-Security/hayabusa?style=social&color=white)](https://github.com/Yamato-Security/hayabusa/stargazers)  
  High-speed open-source Windows event log fast forensics timeline generator and threat-hunting engine built in Rust with built-in Sigma rule matching.

- **[OpenEDR (Comodo / Xcitium)](https://github.com/ComodoSecurity/openedr)** [![GitHub_Stars](https://img.shields.io/github/stars/ComodoSecurity/openedr?style=social&color=white)](https://github.com/ComodoSecurity/openedr/stargazers)  
  Open-source endpoint detection and response agent capturing deep Windows kernel and process telemetry events for behavioral threat detection and hunting.

- **[Sysmon for Linux](https://github.com/Sysinternals/SysmonForLinux)** [![GitHub_Stars](https://img.shields.io/github/stars/Sysinternals/SysmonForLinux?style=social&color=white)](https://github.com/Sysinternals/SysmonForLinux/stargazers)  
  Official open-source Linux port of Microsoft Sysinternals System Monitor using eBPF to log process creations, network sockets, and file activity for EDR pipelines.

- **[Kunai](https://github.com/kunai-project/kunai)** [![GitHub_Stars](https://img.shields.io/github/stars/kunai-project/kunai?style=social&color=white)](https://github.com/kunai-project/kunai/stargazers)  
  Open-source eBPF-based Linux threat-hunting and security monitoring tool providing rich process, network, and filesystem telemetry with low overhead.

- **[Santa (North Pole Security / Google)](https://github.com/northpolesec/santa)** [![GitHub_Stars](https://img.shields.io/github/stars/northpolesec/santa?style=social&color=white)](https://github.com/northpolesec/santa/stargazers)  
  Open-source binary authorization and execution monitoring daemon for macOS providing granular process telemetry and cryptographic allow/block enforcement.

- **[osctrl](https://github.com/jmpsec/osctrl)** [![GitHub_Stars](https://img.shields.io/github/stars/jmpsec/osctrl?style=social&color=white)](https://github.com/jmpsec/osctrl/stargazers)  
  Fast, open-source osquery fleet management and endpoint monitoring control plane designed for distributed threat hunting and live query orchestration.



**Frameworks for building custom systems**: Combine **Wazuh** (host telemetry & active response) with **Velociraptor** (live DFIR & artifact collection), **Osquery + Fleet** (SQL endpoint visibility), **Sysmon / Falco** (deep kernel & process logs), and **Sigma + YARA** (portable detection rules) for a complete open-source EDR platform.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Endpoint detection and live response tools (such as Velociraptor, GRR, and Wazuh active response) possess remote shell, memory dumping, and host isolation capabilities; enforce strict mTLS, MFA, role-based access control (RBAC), and audit logging.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Endpoint-Security-EDR&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Endpoint-Security-EDR&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Endpoint Security & EDR**! If you found this curated list helpful for your security engineering, threat hunting, or SOC workflows, please consider **starring, forking, and sharing** this repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007) — [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
