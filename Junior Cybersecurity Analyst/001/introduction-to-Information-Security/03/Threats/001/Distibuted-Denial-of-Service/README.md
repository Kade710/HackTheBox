# Distributed Denial of Service

---

## Overview

Every domain within Information Security contains unique
risks, threats, and vulnerabilities specific to its scope,
functions, and objectives.

These risks depend on several factors:

- Purpose and functionality of the security domain.
- Technologies and systems being utilized.
- Types of data being processed.
- Sensitivity of the information.
- Inherent architectural vulnerabilities.
- Operational vulnerabilities.

A Distributed Denial of Service (DDoS) attack is a malicious
attempt to disrupt the normal operation of a website,
server, network, or online service by overwhelming its
available resources with excessive traffic.

Unlike a traditional Denial of Service (DoS) attack,
a DDoS attack originates from multiple sources
simultaneously.

---

## Denial of Service vs. Distributed Denial of Service

| Characteristic | DoS | DDoS |
| --- | --- | --- |
| Full Name | Denial of Service | Distributed Denial of Service |
| Attack Source | Single source. | Multiple distributed sources. |
| Primary Objective | Disrupt service availability. | Disrupt service availability. |
| Traffic Origin | Individual attacking system. | Multiple systems or compromised devices. |
| Target | Website, server, network, or service. | Website, server, network, or service. |

> [!NOTE]
> The primary distinction between DoS and DDoS attacks
> is the number and distribution of attack sources.

---

## DDoS Attack Components

A DDoS attack involves three primary components.

| Component | Description |
| --- | --- |
| Attacker | An individual or group responsible for coordinating the attack against a specific target. |
| Botnet | A distributed network of compromised computers, servers, or IoT devices used to generate malicious traffic. |
| Victim | The targeted server, network, website, or online service. |

### The Attacker

The attacker coordinates malicious activity with the
objective of disrupting the availability of a targeted
system or service.

### The Botnet

A botnet is a network of compromised devices that may
be controlled without their owners' knowledge.

#### Common Botnet Devices

- Personal computers.
- Servers.
- Internet of Things (IoT) devices.
- Smart thermostats.
- Security cameras.
- Home routers.

### The Victim

The victim is the targeted system, network, or service
whose resources become overwhelmed by malicious traffic.

---

## How DDoS Attacks Work

DDoS attacks overwhelm targeted resources through
simultaneous traffic originating from multiple sources.

Excessive traffic consumes available network bandwidth
and processing capacity, preventing legitimate users
from accessing the targeted service.

### Attack Concept

```text
                 Attacker
                    |
                    v
                  Botnet
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
     Device 1    Device 2    Device 3
        |           |           |
        +-----------+-----------+
                    |
                    v
              Targeted Service
                    |
                    v
              Resource Exhaustion
                    |
                    v
              Service Disruption
```

### Affected Resources

| Resource | Impact |
| --- | --- |
| Network Bandwidth | Excessive traffic consumes available network capacity. |
| Processing Capacity | Excessive requests overwhelm available processing resources. |
| Service Availability | Legitimate users experience delays or complete service outages. |

### Potential Results

- Reduced system performance.
- Increased response times.
- Network congestion.
- Service unavailability.
- System crashes.
- Complete service outages.

> [!IMPORTANT]
> DDoS attacks primarily target the availability
> principle of the CIA Triad.

---

## Real-World DDoS Attack Example

### Dyn DDoS Attack (2016)

In 2016, a significant DDoS attack targeted Dyn,
a company providing critical internet services.

The attack utilized the Mirai botnet, which consisted
of thousands of compromised IoT devices.

### Incident Overview

| Category | Description |
| --- | --- |
| Year | 2016 |
| Target | Dyn |
| Attack Type | Distributed Denial of Service (DDoS) |
| Botnet | Mirai |
| Compromised Devices | IoT devices, security cameras, and home routers. |
| Geographic Impact | Parts of the United States and Europe. |
| Service Impact | Service disruptions lasting several hours. |

### Affected Services

- Twitter.
- Netflix.
- Reddit.
- More than 50 additional online services.

### Security Lessons

- Compromised IoT devices can contribute to large-scale
  cybersecurity incidents.
- Attacks against critical internet service providers
  can affect numerous dependent organizations.
- DDoS attacks can disrupt services across multiple
  geographic regions.
- Inadequately secured devices can introduce security
  risks beyond their immediate networks.

---

## Impact of DDoS Attacks

DDoS attacks can have significant consequences for
organizations, individuals, and dependent services.

### Financial Impact

Organizations that rely on online services may experience
significant financial losses during service outages.

#### Affected Business Types

- E-commerce websites.
- Online banking services.
- Streaming platforms.
- Other internet-dependent businesses.

#### Potential Consequences

- Lost sales.
- Lost revenue.
- Financial losses resulting from service downtime.

### Reputational Damage

Frequent or prolonged service outages can negatively
affect an organization's reputation.

#### Potential Consequences

- Reduced customer trust.
- Customer dissatisfaction.
- Loss of customers to competitors.

### Operational Disruption

DDoS attacks can interrupt essential services and
prevent organizations from maintaining normal operations.

#### Potential Consequences

- Interrupted business operations.
- Unavailable critical services.
- Reduced operational efficiency.
- Disruption of dependent users and organizations.

### Diversionary Attacks

DDoS attacks may also serve as a distraction for other
malicious activities.

While security teams focus on restoring service
availability, additional security incidents may occur.

#### Associated Threats

- Unauthorized access.
- Data breaches.
- Malware installation.
- Additional security compromises.

> [!WARNING]
> A DDoS attack may be part of a broader cybersecurity
> incident rather than an isolated attempt to disrupt
> service availability.

---

## DDoS Impact Summary

| Impact Category | Consequences |
| --- | --- |
| Financial Impact | Lost sales, revenue, and business opportunities. |
| Reputational Damage | Reduced customer trust and potential customer loss. |
| Operational Disruption | Interrupted business functions and unavailable services. |
| Resource Exhaustion | Overwhelmed network bandwidth and processing capacity. |
| Secondary Security Incidents | Potential data breaches, malware installation, and unauthorized access. |

---

## Key Takeaways

- Denial of Service is commonly abbreviated as `DoS`.
- Distributed Denial of Service is commonly abbreviated
  as `DDoS`.
- Traditional DoS attacks originate from a single source.
- DDoS attacks originate from multiple distributed sources.
- A botnet is a network of compromised devices.
- Computers, servers, and IoT devices may become part
  of a botnet.
- DDoS attacks consume network bandwidth and processing
  capacity.
- DDoS attacks primarily compromise the availability
  principle of the CIA Triad.
- The 2016 Dyn attack utilized the Mirai botnet.
- Compromised IoT devices can contribute to large-scale
  DDoS attacks.
- DDoS attacks can cause financial losses, reputational
  damage, and operational disruptions.
- DDoS attacks may serve as distractions for additional
  malicious activities.

---

