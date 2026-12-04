# Ransomware

---

## Overview

Ransomware is a type of malicious software (`malware`)
that infiltrates computers, servers, and networks,
encrypting valuable files and making them inaccessible.

Attackers demand a ransom payment, often in cryptocurrency,
in exchange for a decryption key that supposedly restores
access to the encrypted information.

### Primary Objectives

- Obtain financial gain through extortion.
- Restrict access to critical information.
- Disrupt organizational operations.
- Exploit the victim's dependence on sensitive data.
- Pressure victims into paying ransom demands.

### Common Targets

| Target | Potential Impact |
| --- | --- |
| Individuals | Loss of access to personal files and sensitive information. |
| Businesses | Financial losses and operational disruptions. |
| Healthcare Organizations | Disrupted patient care and inaccessible medical records. |
| Government Organizations | Disruption of essential public services. |

### Information Security Landscape

![Information Security Structure](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/293/InfoSec.png)

---

## How Ransomware Works

Ransomware attacks typically occur through multiple
stages, beginning with unauthorized access and
progressing to data encryption and financial extortion.

### 1. Initial Access

Attackers gain unauthorized access to a victim's
system or network.

Common methods described in this module include:

- Phishing emails.
- Malicious email attachments.
- Malicious links.
- Exploitation of unpatched software vulnerabilities.

Phishing emails may impersonate trusted sources to
encourage victims to open malicious content.

### 2. Malware Installation

Once initial access is established, ransomware is
introduced into the compromised environment.

The malware may affect computers, servers, and
connected organizational systems.

### 3. Data Encryption

Ransomware uses encryption algorithms to make
valuable information inaccessible without the
appropriate decryption key.

#### Commonly Affected Data

- Documents.
- Photographs.
- Databases.
- Personal information.
- Business-critical files.

### 4. Ransom Demand

After encrypting the victim's information, the
ransomware displays a message demanding payment.

#### Common Ransom Demand Characteristics

- Notification of encrypted information.
- Demand for financial payment.
- Cryptocurrency payment requirements.
- Payment deadlines.
- Threats of permanent data loss.

### 5. Potential Recovery

Attackers claim that payment will result in the
delivery of a decryption key.

However, paying the ransom does not guarantee:

- Delivery of a functional decryption key.
- Successful restoration of encrypted information.
- Complete recovery of affected systems.
- Protection against future ransomware attacks.

> [!WARNING]
> Paying a ransom does not guarantee data recovery
> and may encourage additional criminal activity.

---

## Ransomware Attack Lifecycle

```text
          Initial Access
                |
                v
       Malware Installation
                |
                v
          Data Encryption
                |
                v
           Ransom Demand
                |
                v
      Uncertain Data Recovery
```

---

## Real-World Ransomware Example

### WannaCry Ransomware Attack (2017)

In May 2017, a significant ransomware attack known
as `WannaCry` spread across numerous countries,
affecting individuals, businesses, and critical
infrastructure.

WannaCry exploited a vulnerability in Microsoft
Windows operating systems, particularly systems
that had not installed recent security updates.

### Incident Overview

| Category | Description |
| --- | --- |
| Attack Name | WannaCry |
| Date | May 2017 |
| Attack Type | Ransomware |
| Affected Operating System | Microsoft Windows |
| Affected Computers | More than 200,000 |
| Geographic Impact | More than 150 countries |
| Security Weakness | Unpatched Windows vulnerability |
| Ransom Demand | $300–$600 |
| Payment Method | Bitcoin (BTC) |
| Financial Impact | Billions of dollars in estimated worldwide damages. |

### Impact on Healthcare

The United Kingdom's National Health Service (NHS)
was particularly affected by the WannaCry attack.

#### Operational Consequences

- Inaccessible patient records.
- Canceled surgeries.
- Diverted ambulances.
- Disrupted healthcare services.
- Potential risks to patient safety.

### Security Lessons

- Unpatched systems can introduce significant
  security vulnerabilities.
- Ransomware can disrupt critical infrastructure.
- Healthcare organizations depend heavily on
  information availability.
- Security incidents can have consequences beyond
  financial and digital information losses.

> [!IMPORTANT]
> Maintaining current security updates is essential
> for reducing exposure to known vulnerabilities.

---

## Impact of Ransomware

Ransomware attacks can have severe consequences
for organizations, individuals, and dependent
communities.

### Operational Shutdowns

Ransomware can prevent organizations from accessing
the systems and information required to maintain
normal operations.

#### Potential Consequences

- Interrupted business operations.
- Unavailable critical systems.
- Disrupted essential services.
- Inaccessible organizational information.
- Potential risks to human safety.

### Financial Losses

The financial consequences of ransomware extend
beyond the initial ransom demand.

| Financial Impact | Description |
| --- | --- |
| Ransom Payments | Financial demands made by attackers. |
| Operational Downtime | Revenue losses resulting from interrupted operations. |
| Recovery Costs | Expenses associated with restoring affected systems and information. |
| Security Improvements | Costs associated with implementing additional security measures. |
| Long-Term Revenue Loss | Reduced revenue resulting from reputational damage and lost customer trust. |

### Data Loss

Ransomware may result in permanent information loss,
particularly when backups are unavailable or have
also been compromised.

#### Potential Consequences

- Permanent loss of critical information.
- Loss of personal or corporate records.
- Inability to restore essential systems.
- Extended recovery periods.

> [!IMPORTANT]
> The availability of secure, recoverable backups
> is critical to recovering from ransomware incidents.

### Reputational Damage

High-profile ransomware incidents may negatively
affect an organization's reputation.

#### Potential Consequences

- Reduced customer trust.
- Damage to organizational credibility.
- Long-term revenue decline.

### Continued Criminal Activity

Paying ransom demands may contribute to the
continuation of cybercriminal activities.

#### Potential Consequences

- Financial support for criminal operations.
- Encouragement of additional ransomware attacks.
- Increased risk of future targeting.
- Continuation of financial extortion.

---

## Ransomware Impact Summary

| Impact Category | Consequences |
| --- | --- |
| Operational Shutdown | Interrupted business operations and essential services. |
| Financial Loss | Ransom payments, downtime, recovery expenses, and security improvements. |
| Data Loss | Potential permanent loss of critical information. |
| Reputational Damage | Reduced customer trust and long-term revenue decline. |
| Human Safety | Potential risks to individuals dependent on critical services. |
| Secondary Impact | Disruption affecting customers, communities, and dependent organizations. |
| Continued Cybercrime | Financial incentives for additional ransomware attacks. |

---

## Broader Impact of Ransomware

Ransomware does not exclusively affect the
organization or individual directly targeted.

Organizations providing essential services may
have numerous individuals and communities
depending on their continued availability.

### Dependent Services

- Healthcare services.
- Educational institutions.
- Public information services.
- Government services.
- Commercial services.

Disruptions to these organizations can create
widespread consequences for individuals who
depend on their resources and services.

---

## Global Economic Impact

Cybercrime represents a significant financial
threat to individuals, businesses, governments,
and the global economy.

Cybersecurity Ventures projected that annual
global cybercrime costs would reach trillions
of dollars by 2025.

> [!NOTE]
> This projection concerns cybercrime as a whole,
> rather than ransomware exclusively.

### Reference

- [Cybersecurity Ventures — Cybercrime Report](https://cybersecurityventures.com/hackerpocalypse-cybercrime-report-2016/)

---

## Key Takeaways

- Ransomware is a type of malicious software (`malware`).
- Ransomware encrypts valuable information and restricts
  access to affected files.
- Financial extortion is the primary motivation behind
  typical ransomware attacks.
- Phishing emails, malicious attachments, malicious links,
  and unpatched vulnerabilities can provide initial access.
- Attackers commonly demand payment in cryptocurrency.
- Paying a ransom does not guarantee successful recovery.
- WannaCry was a major ransomware attack that occurred
  in May 2017.
- WannaCry exploited a vulnerability in Microsoft Windows.
- Unpatched systems increase exposure to known security
  vulnerabilities.
- Ransomware can cause operational shutdowns, financial
  losses, data loss, and reputational damage.
- Secure backups are critical to information recovery.
- Ransomware incidents affecting critical infrastructure
  may endanger human safety.
- Ransomware can affect both direct victims and individuals
  who depend on compromised services.
- Paying ransom demands may encourage continued
  cybercriminal activity.

---
