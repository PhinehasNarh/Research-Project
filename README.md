# Zero Trust Architecture: A Case Study of Developing a Zero-Trust Network Architecture for EITBS

**Phinehas Narh Tetteh et al.**
Bachelor of Technology in Cyber Security, Final Year Research Project
Accra Technical University, 2025

---

## Overview

This research investigates the application of Zero Trust Architecture (ZTA) as a practical security framework for a real-world organization. Using Engineering IT and Business Solutions (EITBS) as a case study, the project moves beyond theoretical treatment of Zero Trust to produce a concrete network architecture design grounded in the organization's actual infrastructure, threat profile, and operational constraints.

The central premise of the work is that traditional perimeter-based network security models are fundamentally inadequate for modern enterprise environments, where the boundaries between internal and external networks have collapsed. Zero Trust reframes the security posture around the principle of "never trust, always verify," requiring continuous authentication, strict least-privilege access control, and micro-segmentation regardless of where a request originates.

## Research Objectives

- Evaluate the existing network architecture at EITBS and identify trust boundary weaknesses, implicit-trust assumptions, and lateral movement risks.
- Apply the NIST Special Publication 800-207 Zero Trust Architecture framework to design a practical replacement architecture tailored to the organization's scale and operational requirements.
- Produce a phased migration roadmap that allows the organization to transition from the existing perimeter model to a Zero Trust posture without disrupting business continuity.
- Document the design with architecture diagrams, control mappings, and implementation evidence suitable for organizational adoption.

## Methodology

The study combines a review of current ZTA frameworks and standards with direct analysis of the EITBS network environment. Threat modeling was conducted against the existing infrastructure to establish a baseline risk profile. The proposed architecture was then designed against NIST SP 800-207 control requirements, with each architectural decision mapped to a specific trust boundary weakness identified during analysis.

The migration roadmap is organized into phased stages prioritized by risk exposure, allowing the organization to realize early security improvements while working toward a complete Zero Trust posture over time.

## Key Frameworks and Standards

- NIST Special Publication 800-207: Zero Trust Architecture
- MITRE ATT&CK: adversary tactics used in threat modeling
- ISO/IEC 27001:2022, referenced for governance and control alignment

## Repository Contents

- `P. Narh et al. [ATU-BTECH CYBER SECURITY PROJECT]- 2025-1.pdf` : Full research report including literature review, threat analysis, proposed architecture, and migration roadmap.

## Related Work

The device-level component of this research, specifically the continuous trust scoring component at the session and browser layer, is explored in a companion implementation:
[Browser-Trust](https://github.com/PhinehasNarh/Browser-Trust)

## Contact

Phinehas Narh Tetteh
phinehastettehnarh@gmail.com
[LinkedIn](https://www.linkedin.com/in/phinehas-narh-49310728b)
