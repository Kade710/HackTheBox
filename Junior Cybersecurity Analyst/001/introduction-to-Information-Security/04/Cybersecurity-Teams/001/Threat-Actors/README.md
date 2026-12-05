# Threat Actors

---

## Overview

A Threat Actor is an individual or organized group
responsible for conducting malicious cyber operations
against targeted systems, networks, or organizations.

Threat actors may operate independently or collaborate
within organized teams consisting of individuals with
specialized technical and nontechnical skills.

### Common Characteristics

- Specialized technical knowledge.
- Psychological manipulation techniques.
- Strategic planning and coordination.
- Unauthorized system and network access.
- Exploitation of security vulnerabilities.
- Financial, political, ideological, or personal motivations.

### Information Security Landscape

![Information Security Structure](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/293/InfoSec.png)

---

## Threat Actors vs. Cybersecurity Teams

Threat actors may utilize techniques similar to those
employed by authorized offensive security professionals.

However, their intentions and authorization distinguish
their activities from legitimate cybersecurity operations.

| Team | Primary Function | Objective |
| --- | --- | --- |
| Threat Actors | Malicious offensive operations. | Compromise systems and exploit organizational resources. |
| Red Team | Authorized offensive security operations. | Identify vulnerabilities and improve organizational security. |
| Blue Team | Defensive security operations. | Protect systems and detect malicious activity. |

> [!IMPORTANT]
> Red Teams may utilize techniques similar to those
> employed by malicious threat actors, but their
> activities are authorized and intended to improve
> organizational security.

---

## Threat Actor Classifications

Threat actors may operate as organized teams or
independent individuals.

### Organized Threat Actor Teams

Organized threat actor teams consist of individuals
with specialized skills who collaborate to conduct
malicious cyber operations.

#### Common Characteristics

- Specialized team roles.
- Coordinated activities.
- Shared objectives.
- Strategic planning.
- Diverse technical capabilities.
- Sophisticated cyber operations.

### Independent Threat Actors

Independent threat actors, sometimes referred to as
`Lone Wolves`, conduct cyberattacks without the
support of an organized team.

#### Common Characteristics

- Independent operations.
- Diverse technical skills.
- Autonomous decision-making.
- Potentially limited resources.
- Personal, financial, or ideological motivations.

Independent threat actors may conduct activities ranging
from basic phishing attacks to sophisticated malware
development.

Their capabilities depend on their individual expertise,
resources, and objectives.

### Threat Actor Comparison

| Characteristic | Organized Teams | Independent Actors |
| --- | --- | --- |
| Structure | Multiple collaborating individuals. | Individual operator. |
| Skills | Distributed across specialized members. | Concentrated within one individual. |
| Resources | Potentially greater collective resources. | Dependent on individual resources. |
| Coordination | Requires communication and strategic coordination. | Operates autonomously. |
| Motivations | Financial, political, ideological, or strategic. | Personal, financial, or ideological. |

> [!NOTE]
> Independent threat actors may possess fewer resources
> than organized groups but can still represent
> significant cybersecurity threats.

---

## Threat Actor Team Structure

Organized threat actor teams may consist of multiple
specialists responsible for different aspects of
malicious cyber operations.

### Specialized Roles

| Role | Responsibility |
| --- | --- |
| Expert Programmer | Develops custom malware and software targeting system vulnerabilities. |
| Network Specialist | Analyzes network infrastructure and identifies security weaknesses. |
| Social Engineer | Uses psychological manipulation to obtain sensitive information or unauthorized access. |
| Data Analyst | Processes stolen information to identify valuable intelligence. |
| Reconnaissance Specialist | Gathers information about targeted organizations, systems, and personnel. |
| Exploitation Specialist | Focuses on exploiting software and network vulnerabilities. |
| Exfiltration Specialist | Focuses on unauthorized data extraction from compromised environments. |
| Team Leader / Strategist | Coordinates activities, establishes objectives, and oversees operations. |

---

### Expert Programmers

Expert programmers possess software development skills
that may be used to create malicious software targeting
organizational systems.

#### Associated Technologies

- Custom malware.
- Rootkits.
- Custom scripts.
- Software vulnerabilities.

---

### Network Specialists

Network specialists possess knowledge of network
architectures and digital infrastructure.

#### Areas of Focus

- Network infrastructure.
- System configurations.
- Network vulnerabilities.
- Organizational security weaknesses.

---

### Social Engineers

Social engineers exploit human behavior and
psychological vulnerabilities to compromise
organizational security.

#### Primary Objectives

- Obtain confidential information.
- Acquire authentication credentials.
- Exploit human trust.
- Manipulate individuals into compromising security.

---

### Data Analysts

Data analysts process compromised information to
identify intelligence relevant to the threat actor's
objectives.

#### Potentially Targeted Information

- Financial information.
- Confidential business information.
- Trade secrets.
- Sensitive organizational data.

---

### Reconnaissance Specialists

Reconnaissance specialists gather information about
targeted organizations and their environments.

#### Areas of Focus

- Organizational infrastructure.
- System configurations.
- Potential vulnerabilities.
- Employee behavior.
- Publicly available information.

#### Associated Techniques

- Network scanning.
- Open-Source Intelligence (`OSINT`).
- Social engineering.

---

### Exploitation Specialists

Exploitation specialists focus on compromising
systems through software or network vulnerabilities.

#### Associated Technologies

- Malware.
- Rootkits.
- Custom scripts.
- Vulnerability exploitation.

---

### Exfiltration Specialists

Exfiltration specialists focus on the unauthorized
extraction of information from compromised environments.

#### Associated Technologies and Activities

- Encrypted communication channels.
- Data obfuscation.
- Virtual Private Networks (`VPNs`).
- Unauthorized data transfers.
- Ransomware-related activities.

> [!NOTE]
> Technologies such as encryption, VPNs, and network
> scanners also have legitimate cybersecurity uses.
> Their presence alone does not establish malicious intent.

---

### Team Leaders and Strategists

Team leaders oversee the coordination and strategic
direction of organized threat actor operations.

#### Primary Responsibilities

- Establish operational objectives.
- Coordinate specialized team members.
- Develop operational strategies.
- Oversee planning and communication.
- Ensure activities align with organizational objectives.

---

## Threat Actor Tools and Techniques

Threat actors may utilize various technologies and
techniques depending on their capabilities and objectives.

| Tool or Technique | Associated Function |
| --- | --- |
| Network Scanners | Identification of network resources and potential weaknesses. |
| Open-Source Intelligence (OSINT) | Collection of publicly available information. |
| Social Engineering | Psychological manipulation of targeted individuals. |
| Malware | Malicious software used to compromise systems. |
| Rootkits | Software associated with concealed unauthorized system access. |
| Custom Scripts | Software developed for specialized operations. |
| Encrypted Communications | Protection of communication contents from unauthorized inspection. |
| Data Obfuscation | Concealment or alteration of data representation. |
| Virtual Private Networks (VPNs) | Establishment of private network communication channels. |
| Ransomware | Malicious software associated with data encryption and financial extortion. |

---

## Threat Actor Operational Characteristics

Sophisticated threat actors may prioritize stealth
and prolonged unauthorized activity rather than
aggressive or immediately detectable attacks.

### High-Visibility Activities

Certain malicious activities may generate noticeable
security alerts or indicators of compromise.

Examples include:

- Brute-force attacks.
- Detectable malware.
- Aggressive network activity.
- Activities triggering antivirus alerts.

### Low and Slow Operations

The term `Low and Slow` describes malicious activity
characterized by gradual operations that may remain
undetected for extended periods.

#### Detection Challenges

- Malicious activity may occur gradually.
- Unauthorized access may resemble legitimate activity.
- Individual events may not immediately appear suspicious.
- Compromised environments may remain undetected.

> [!IMPORTANT]
> The absence of immediate security alerts does not
> necessarily indicate the absence of malicious activity.

---

## Threat Actor Objectives

Threat actors seek to infiltrate and exploit targeted
systems or networks for various financial, strategic,
political, ideological, or personal objectives.

### Primary Motivations

| Motivation | Description |
| --- | --- |
| Financial Gain | Obtaining money through theft, fraud, or the sale of stolen information. |
| Espionage | Obtaining confidential government or corporate information for strategic advantage. |
| Disruption | Interfering with organizational systems, services, or information. |
| Ideological Goals | Promoting political, religious, or social causes through malicious cyber activity. |
| Revenge | Retaliating against individuals or organizations for perceived wrongs. |

---

### Financial Gain

Financial gain is a common motivation behind
malicious cyber operations.

#### Associated Activities

- Financial theft.
- Fraudulent transactions.
- Theft of valuable information.
- Sale of stolen information on the dark web.

---

### Espionage

Espionage involves obtaining confidential information
to provide strategic advantages to threat actors
or their sponsors.

#### Potential Targets

- Government organizations.
- Corporations.
- Confidential government information.
- Sensitive corporate information.
- Trade secrets.

---

### Disruption

Some threat actors seek to interfere with normal
organizational operations rather than exclusively
pursuing financial gain.

#### Associated Activities

- Service disruption.
- System shutdowns.
- Unauthorized data deletion.
- Distribution of misinformation.

---

### Ideological Goals

Some threat actors conduct malicious cyber operations
to promote political, religious, or social causes.

These actors may target organizations whose activities
or beliefs conflict with their own objectives.

#### Common Motivations

- Political beliefs.
- Religious beliefs.
- Social causes.
- Opposition to targeted organizations.

---

### Revenge

Revenge-driven threat actors conduct malicious
activities in retaliation for perceived wrongs.

Their objectives may involve causing harm to
specific individuals or organizations.

---

## Threat Actor Objectives Summary

| Objective | Potential Consequences |
| --- | --- |
| Financial Gain | Financial theft, fraud, and information theft. |
| Espionage | Exposure of confidential information and loss of strategic advantage. |
| Disruption | Service outages, data destruction, and operational interruptions. |
| Ideological Goals | Targeted attacks and distribution of misinformation. |
| Revenge | Intentional harm against targeted individuals or organizations. |

---

## Key Takeaways

- A Threat Actor may be an individual or an organized
  group conducting malicious cyber operations.
- Threat actors differ from authorized Red Teams in
  their intentions and authorization.
- Organized threat actor teams may contain individuals
  with specialized technical and nontechnical skills.
- Independent threat actors are sometimes referred to
  as `Lone Wolves`.
- Independent actors can represent significant threats
  despite potentially limited resources.
- Expert programmers may develop custom malware.
- Network specialists identify infrastructure weaknesses.
- Social engineers exploit psychological vulnerabilities.
- Data analysts process compromised information.
- Reconnaissance specialists gather information about
  targeted organizations.
- Exploitation specialists focus on software and
  network vulnerabilities.
- Exfiltration specialists focus on unauthorized
  information extraction.
- Team leaders coordinate activities and establish
  strategic objectives.
- Open-Source Intelligence is commonly abbreviated
  as `OSINT`.
- Virtual Private Network is commonly abbreviated
  as `VPN`.
- Sophisticated threat actors may employ `Low and Slow`
  operational characteristics.
- Financial gain, espionage, disruption, ideological
  goals, and revenge are common threat actor motivations.
- Understanding threat actor capabilities and motivations
  is important for identifying organizational security
  risks.

---
