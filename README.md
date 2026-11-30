# IAM Lab – Microsoft Entra ID (SC-300)

This is a hands-on lab I built while studying for the Microsoft SC-300 (Identity and Access Administrator) exam. Instead of only reading the theory, I wanted to set up a real tenant and try every feature myself, from the first login to managing app identities.

Every module explains what I did, why I made each choice, and includes screenshots of the result.

## The scenario

GrapeTech is a fictional small company with its own custom domain (grapetech.online). It has 15 employees across HR, Operations, IT, Finance and Sales, plus an external contractor as a guest user. I'm the Global Administrator, and the goal was to secure and manage the identities of this company the way a real organisation would.

## Modules

|#|Module|What's inside|
|-|-|-|
|1|[Set up domain and users](IAM%20Project%20Entra%20ID/1.%20Set%20up%20domain%20and%20users)|Custom domain, bulk user creation, B2B guests, baseline user settings, break-glass accounts, dynamic groups, group-based licensing, administrative units|
|2|[CA policies, MFA, SSPR](IAM%20Project%20Entra%20ID/2.%20CA%20policies,%20MFA,%20SSPR)|Security defaults vs Conditional Access, three CA policies, authentication methods, phishing-resistant MFA, self-service password reset|
|3|[Identity Protection](IAM%20Project%20Entra%20ID/3.%20Identity%20Protection)|Custom banned password list, risk policies, a real risk detection triggered by signing in through Tor|
|4|[PIM](IAM%20Project%20Entra%20ID/4.%20PIM)|Eligible role assignment, activation with MFA, justification and approval, full lifecycle test through to the audit log|
|5|[Entitlement Management and Access Reviews](IAM%20Project%20Entra%20ID/5.%20Entitle%20Management%20and%20Access%20review)|Catalogs, access packages, approval workflow, recurring access reviews, onboarding lifecycle workflow|
|6|[Workload identities](IAM%20Project%20Entra%20ID/6.%20Workload%20identities)|App registrations, service principals, Azure Key Vault, managed identities, enterprise applications|

## Tools used

* Microsoft Entra ID (P2 licence)
* Microsoft Authenticator
* Azure (Key Vault, Function App)
* PowerShell
* Namecheap (domain registration)
* Tor Browser (risk detection test)

## What I took away from it

\[Two or three sentences in your own words: what you found hardest, what surprised you, or what you'd do differently next time.]

## About me

I'm a winemaker moving into cyber security, with a focus on SOC analysis and identity and access management. This lab is part of my portfolio.

Certifications: CompTIA Security+, Network+, Microsoft SC-300, SC-900, AZ-900, AB-900, Google Cybersecurity Certificate.

