# Investigate a Threat Landscape

## Overview

This lab was completed using Cisco Packet Tracer as part of my cybersecurity training.

The objective was to investigate common vulnerabilities that attackers exploit in real-world environments and understand how proper security configuration can mitigate those risks.

## Objectives

- Investigate an insecure home network configuration
- Examine how phishing attacks spread malware
- Explore rogue wireless access points and DNS hijacking attacks



# Part 1 – Network Configuration Vulnerability

## Scenario

A home wireless router was configured with an open guest network.

Although guest users should only have Internet access, the router was misconfigured, allowing devices connected to the guest network to communicate with internal devices.

Using a smartphone connected to the guest Wi-Fi, I confirmed that an internal webcam could be reached through the guest network.

## Findings

- Guest network was enabled
- Internal devices were reachable from the guest network
- Router still used default administrator credentials
- Wireless security settings were poorly configured

## Risks

- Unauthorized access to internal devices
- Surveillance through compromised IoT devices
- Lateral movement inside the network
- Exposure of private home resources

## Mitigation

- Disable guest access to the local LAN
- Replace default administrator credentials
- Enable WPA2/WPA3 security
- Configure strong wireless passwords
- Disable unused wireless radios
- Keep router firmware updated



# Part 2 – Phishing Attack

## Scenario

A phishing email was crafted and delivered to multiple users within a simulated office network.

Victims were encouraged to visit a malicious website disguised as a legitimate resource.

## Findings

The phishing attack demonstrated how attackers exploit human trust instead of technical vulnerabilities.

Once the victim visited the malicious website, malware execution was simulated.

## Risks

- Credential theft
- Malware infection
- Lateral spread across the organization
- Data exfiltration

## Mitigation

- User awareness training
- Email filtering
- Web filtering
- Endpoint protection
- Multi-factor authentication



# Part 3 – Rogue Wireless Access Point and DNS Hijacking

## Scenario

A threat actor deployed a rogue wireless access point inside a public café.

After connecting, victims received malicious DNS settings through DHCP.

Attempts to visit a legitimate website were redirected to a malicious server.

## Findings

The attack combined:

- Rogue Access Point
- DHCP
- DNS Hijacking
- Man-in-the-Middle techniques

## Risks

- Credential theft
- Session hijacking
- Malware delivery
- Traffic interception

## Mitigation

- Verify trusted Wi-Fi networks
- Use VPNs on public Wi-Fi
- Use HTTPS
- Configure DNS security
- Educate users about Evil Twin attacks



# Skills Demonstrated

- Network Security
- Vulnerability Assessment
- Packet Tracer
- Wireless Security
- DNS Security
- Threat Analysis
- Risk Mitigation
- Security Best Practices



# Key Takeaways

This lab reinforced that many successful cyber attacks do not rely on sophisticated exploits. Instead, they take advantage of weak configurations, default credentials, insecure wireless networks, and user behavior. Applying basic security best practices significantly reduces the attack surface.
