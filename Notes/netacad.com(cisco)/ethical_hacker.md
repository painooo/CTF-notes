# Ethical Hacker Course Notes
- Goals:
    1. Explain the importance of methodological ethical hacking and penetration testing
    2. Create penetration testing preliminary documents
    3. Perform information gathering and vulnerability scanning activities
    4. Explain how social engineering attacks succeed 
    5. Explain how to exploit wired and wireless network vulnerabilities
    6. Explain how to exploit application-based vulnerabilities
    7. Explain how to exploit cloud, mobile, and IoT security vulnerabilities
    8. Explain how to perform post-exploitation activities
    9. Create a penetration testing report
    10. Classify pentesting tools by use case

## Module 1
- Objectives:
    1. Explain the importance of ethical hacking and penetration testing
    2. Explain different types of penetration testing methodologies and frameworks
    3. Configure a virtual machine for your penetration testing learning experience
- Ethical hacker: a person who acts as an attacker to evaluate the security of a computer network in order to minimize risk
- "the scope" aka the permission to attack (what you can and can't attack)
- The process an ethical hacker does to analyze a computer network is known as security penetration testing or ethical hacking
- Penetration testing is needed because we have to test the validity of existing defenses and whether they are able to protect what it is they're protecting

#### Lab #1 - Researching PenTesting Careers 
- Objectives:
    1. Conduct a Penetration Tester Job Search
    2. Analyze Penetration Tester Job Requirements
    3. Discover Resources to Further Your Career
- The National Initiative for Cybersecurity Careers and Studies (NICCS) [Cyber Career Pathways Tool](https://niccs.cisa.gov/tools/cyber-career-pathways-tool): good general reference to explore different job roles
- Internet Job Boards:
    - [indeed.com](indeed.com)
    - [glassdoor.com](glassdoor.com)
    - [linkedin.com](linkedin.com)
    - [monster.com](monster.com)
    - ...
- Jobs Table:
    - | Job Title                                                    | Company Name          | Level (Entry, Mid, Senior) | Location      | Internet Job Board Source |
        |--------------------------------------------------------------|-----------------------|----------------------------|---------------|---------------------------|
        | SOC Cybersecurity Intern (Las Vegas)                         | Caesars Entertainment | Entry                      | Las Vegas, NV | Monster                   |
        | Cyber Identity - SailPoint ISC Analyst - Security Engineer I | Deloitte              | Entry                      | Las Vegas, NV | Monster                   |
        | SOC Analyst                                                  | CGI                   | Entry                      | Rockville, MD | LinkedIn                  |
        | IT Security Associate                                        | University of Miami   | Entry                      | Miami, FL     | LinkedIn                  |
        | Cybersecurity Lead Identity Access Management Engineer       | Caesars Entertainment | Mid                        | Las Vegas, NV | LinkedIn                  |
        | Staff Security Engineer                                      | The Hershey Company   | Mid                        | Hershey, PA   | Indeed                    |
- Duties + Certification Table:
    - | Job Title | Duties | Required Skills | Required Experience | Required Training and Certification |
		|---|---|---|---|---|
		| SOC Cybersecurity Intern (Las Vegas) | - Supports the SOC in detecting, anaylzing, and responding to cybersecurity threats | - Strong analytical, problem solving, and attention-to-detail skills <br>- Must be able to work in a fast paced, collaborative environment | N/A | - College Junior/Senior in technology related degree<br>- Foundational Knowledge, prefers: Security+, CySA+, etc |
		| Cyber Identity - SailPoint ISC Analyst - Security Engineer I | - Support management of SailPoint ISC solutions <br>- Assist onboarding sources, applications, identities, and platforms into SailPoint ISC <br>- Support a variety of activities across different platforms <br>- Perform issue triage, maintenance support, testing, validation, and documentation activities <br>- Collaborate with teams | - Ability to work independently and with teams<br>- Strong attention to detail and good quality products<br>- Ability to build and sustain professional relationships<br>- Ability to lead projects<br>- Ability to manage and prioritize multiple tasks in a fast-paced environment<br>- Strong interperonsal skills - professional demeanor<br>- Ability to meet deadlines<br>- Ability to provide guidance to others | - 0-2 years experience in cybersecurity or technology related role<br>- Experience in Windows, Linux, or Unix administration<br>- Experience with enterprise infrastructure components (think: AD, LDAP, HR apps)<br>- Experience documenting activites | - Bachelor's degree in cybersecurity, CS, IS, engineering, business, or equivalent experience<br>- SailPoint Identity Security Cloud Certification or SailPoint University training |
		| SOC Analyst | - Monitor Security Information and Event Management (SIEM) platforms and other security tools for suspicious activity and alerts<br>- Perform initial triage and analysis of cybersecurity incidents and events<br>- Investigate alerts, threats, and documents<br>- Escalate incidents when appropriate<br>- Support vulnerability management activities<br>- Maintain detailed documentation<br>- Participate in continuous monitoring and SOC activities<br>- Assist with threat detection, log analysis, and event correlation<br>- Follow established procedures and processes<br>- Collaborate with government personnel and technical teams | - Strong analytical, problem solving, and communication skills<br>- Ability to analyze security alerts and follow documented procedures and processes | - Familiarity with SIEM tools, endpoint security solutions, vulnerability scanners, or ticketing systems<br>- Previous internship, military, help desk, IT, or SOC experience<br>- Experience supporting federal government environments | - Bachelor's degree in cybersecurity or other related disciplines<br>- Fundamental knowledge of cybersecurity principles, threats, vulnerabilities, and best practices<br>- Basic knowledge of OS, networking, and security technologies<br>- CompTIA Security+<br>- ISC2 Certified in Cybersecurity (CC)<br>- GIAC Foundational Certifications |
		| IT Security Associate | - Monitor security alerts and events from SIEM or other security tools<br>- Assist with intial triage and analysis of security incidents<br>- Escalate threats when appropriate<br>- Document incidents, investigations, response actions in ticketing systems<br>- Assist in tuning detection rules and improving alert fidelity (how much the alert actually matters/how faithful the alert is to a certain category)<br>- Support vulnerability management and threat intelligent initiatives<br>- Maintain awareness of current threat landscape and attack techniques<br>- Follow established playbooks and standard operating procedures (SOPs)<br>- Contribute to the improvement of SOPs and documentation<br>- Assist with ascess verification and identity management (such as password reset)<br>- Participate in on-call rotations or emergency response<br>- Perform *other* assigned duties<br>- Adhere to university policies | - Ability to communicate in both oral and written form<br>- Ability to learn new procedures, technologies, protocols, etc<br>- Ability to work in teams<br>- Skilled in office related tools<br>- Strong and clear written and verbal communication | N/A | - Associates degree is related fields |
		| Cybersecurity Lead Identity Access Management Engineer | - Lead and mentor teams<br>- Oversee strategic direction of Identity and Access Management (IAM) practices and solutions, collaborating with senior leadership to better align with broader intiatives<br>- Manage, integrate, and configure the Okta IAM platform, ensuring long-term scaling<br>- Design workflows for provisioning, deprovisioning, and MFA solutions<br>- Oversee implementation and improvement of Idira Priviledged Access Management (PAM) practices<br>- Enforce access policies & monitor priviledged access behavior<br>- Lead implementation and improvement of SailPoint Identity Governance & Administration (IGA) solutions<br>- Oversee creation of role-based access controls (RBAC), user certifications, and periodic access reviews<br>- Collaborate with risk-management teams<br>- Oversee and ensure IAM-related tickets are resolved in a timely manner (within ServiceNow or other ticketing services), ensure compliance with SLAs<br>- Work with IAM teams<br>- Identify bottlenecks and optimize workflows<br>- Analyze tickets trends and ensure improvement of IAM system reliability<br>- Work with IT, security, compliance, and business units to understand and implement IAM solutions which align with the organization's goals<br>- Serve as subject matter expert (SME) for IAM issues and advise senior leadership<br>- Present IAM reports and progress updates to executives and stakeholders<br>- Lead and manage IAM issues and complex troubleshooting efforts<br>- Drive post-incident reviews, preventing recurrence<br>- Work with other Cybersecurity teams to address issues relating to breaches and unauthorized access within IAM systems<br>- Continuously improve proccesses and tools<br>- Evaluate and reccomend new IAM tools and best practices<br>- Stay in trend with IAM, PAM, and IGA related technologies | - Strong communication and presentation skills<br>- Excellent problem-solving, troubleshooting, and analytical skills<br>- Strong technical skills in scripting for automation and integration<br>- Proven leadership skills | - 7+ years of experience in administering IAM solutions + at least 3 years in lead/managerial roles<br>- Extensive experience with Okta, Idira, and SailPoint in an enterprise environment<br>- Expertise in ServiceNow or other ticketing systems, focusing on SLA management & optimizations<br>- In-depth knowledge of regulatory frameworks like SOX, GDPR, HIPAA, and NIST<br>- Strong understanding of IAM, PAM, and IGA frameworks | - Bachelor's degree in CS, IS, or other related fields/working experience |
		| Staff Security Engineer | - Lead the evaluation, architecture, design, and implementation of security solutions across multiple disciplines, translating business needs and cyber risks into practical engineering priorities.<br>- Define security service objectives and roadmaps; assess maturity and capability gaps, and improve control effectiveness, coverage, reliability, and long-term supportability.<br>- Lead complex, cross-functional engineering projects from requirements and planning through delivery, measurement, and sustainable operations, coordinating resources, dependencies, and risks.<br>- Develop automation, platform integrations, and continuous control monitoring using scripting, APIs, orchestration, and modern engineering practices to improve scale and efficiency.<br>- Establish and track meaningful metrics for service health, control effectiveness, coverage, maturity, and operational performance to guide improvement.<br>- Apply security policies, standards, and architecture principles to enterprise technology decisions; advise internal partners and service providers on secure design and operations.<br>- Mentor Security Engineers and service-provider resources, sharing expertise and promoting consistent troubleshooting, engineering, and service-delivery practices. | - Strong communications & problem-solving skills<br>- Ability to mentor and influence without a supervisory authority<br>- Strong tech judgement (understanding trends) | - 5+ years in cybersecurity<br>- Tech expertise across >=6 security domains (such as endpoint/workload, network, email/web, data, identity, cloud/container or OT security; vulnerability management, configuration management, threat intelligence, automation, or SIEM)<br>- Broad knowledge of enterprise IT infrastructure<br>- Experience with IT service management practices<br>- Hands-on experience in automating services and integration | - Bachelor's degree in CS, cybersecurity, or other related fields (prefers Master's)<br>- Prefers GSE, GDSA, GCIA, GCIH, GSEC, GCDA, or CISSP certifications |
- Certifications:
    - CompTIA Security+
    - CompTIA CySA+
    - SailPoint Identity Security Cloud Certification
    - ISC2 - Certified in CC
    - GIAC Certifications
    - CISSP Certification
    - CISA Certification
    - CISM Certification
    - CompTIA PenTest+
    - Cicso CCNP & CCIE
    - Certified Ethical Hacker (CEH - EC-Council)
- Resources for certifications vary, but commonly study material may be found on..
    - Provider websites
    - Free books & videos
    - Courses offered by universities
    - Courses offered online on Udemy or Coursera
    - Cybersecurity institutes offer training courses
## Module 1 - Continued
- Threat Actors (malicious attackers)
    - Organized Crime: well funded & motivated groups who use any and all of the latest attack techniques for monetary gain
    - Hacktivists: motivated to make a point, commonly done by stealing sensitive data to embarrass or financially affect a target
    - State-Sponsored Attackers: cyber war and cyber esponiage; governments utilizing cyber attacks against opponents
    - Insider Threats: a threat originating from inside; motiviations vary but commonly include revenge or money (sometimes it's just a mistake)
- Methodologies
    - Allow for systematic & organized ways to approach pentesting engagements
    - Documenting approaches with methodologies and standards allows for accountability
    - Prevents going off scope in a pentest
    - Provides evidence that the methods are tried, true, and valid & provides documentation of methods (known methodologies are often used by many people)
- Environmental considerations for different tests:
    1. Network Infrastructure Tests
        - Can focus on different things like..
            - the actual network infrastructure: evaluating hardware & supporting resources (AAA servers and ISPs)
            - the wireless infrastructure: evaluating security mechanisms & cryptographic methods
    2. Application-Based Tests
        - Testing for a wide range of weaknesses in applications
            - Includes, but not limited to: misconfigurations, input validation vulns, injection vulns, and logic flaws
        - Resource: Open Web Application Security Project (OWASP)
    3. Penetration Testing in the Cloud
        - Responsiblities regarding cloud security varies
            - Security is the responsibility of both customer and provider
                - Amazon has the [Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) which details this relationship in AWS
                - Responsibilities often depends on the cloud model (SaaS, PaaS, IaaS)
            - Responsibility must be worked out before a contact is signed
        - Overall, one must ensure the CSP has the same layers of security (logical, physical, and administrative) as one would have for their own services
        - It is important to understand what can and cannot be done
            - Most CSPs have detailed guidelines (e.g [AWS](https://aws.amazon.com/security/penetration-testing/))
- TIP: bug bounty programs allow for researchers and pentesters to recieve recognition (and sometimes monetary gains)
    - BB allows for finding security vulnerabilities before threat actors do
- Types of tests (perspective & amount of information given):
    1. Unknown-Environment Test
        - Tester has very limited information on the target
            - Typically starts out with the tester gathering more information on the target
        - Gives tester the perspective of what an actual attacker would have
        - Also allows for defense exercises to happen
    2. Known-Environment Test
        - Tester has significant amount of information on the target
        - Goal is to identify as many security holes as possible
    3. Partially Known Environment Test
        - Hybrid between known and unknown tests
        - Tester has limited, but sufficient information on the target
        - Gives tester the perspective of an attacker within a system
- Common methodologies & standards
    - [MITRE ATT&CK](https://attack.mitre.org): for learning about an adversary's tactics, techniques, and procedures (TTP)
    - [OWASP WSTG](https://owasp.org/projects/web-security-testing-guide): comprehensive guide focused on web app testing
    - [NIST SP 800-115](https://csrc.nist.gov/publications/detail/sp/800-115/final): guidelines for planning and conducting pentests (is considered industry standard)
    - [OSSTMM](https://www.isecom.org/): presents repeatable and consistence security testing
    - [PTES](http://www.pentest-standard.org): provides information on attacks & methods + latest tools available
    - [ISSAF](https://untrustednetwork.net/files/issaf0.2.1.pdf): is historically influential (no longer maintained)
#### Lab #2 - Compare Pentesting Methodologies
- Current Date: 12/21/2026
- OSSTMM
    - v3, copyright 2010
    - Developed by ISECOM who develops open, fact-based, neutral methodologies
    - Primary Purpose: provide a scientific methodology for the accurate characterization of OpSec through examination and correlation in a consistent and reliable way
    - Secondary Purpose: provide guidelines which allow an analyst to perform an OSSTMM certified audit
        - Guidelines assure...
            1. Test was conducted thoroughly
            2. Test included all necessary channels
            3. Posture of the test complies with law
            4. Results are measurable in a quantifiable way
            5. Results are consistent and repeatable
            6. Results contain only fact derived from tests
    - 10 steps of applying OSSTMM (w/ 4PP + Trifecta)
        1. Passively collect data to comprehend target
        2. Actively test operations by agitating operations beyond baseline
        3. Analyze data recieved directly from operations tested
        4. Analyze indirect data from resources and operators (workers/programs)
        5. Correlate and reconcile intel from steps 3 & 4 to determine OpSec processes
        6. Determine and reconcile errors
        7. Derive metrics from both normal (1) and agitated (2) operations
        8. Correlate and reconcile intel from normal and agitated oeprations to determine optimal level of protection and control
        9. Map the optimal state of operations (step 8) to proccesses (step 5)
        10. Create a gap analysis to determine what enhancements are needed for processes (step 5) to achieve optimal state (step 8)
- PTES
    - v1.0
    - Sections:
        1. Pre-engagement Interactions
        2. Intelligence Gathering
        3. Threat Modeling
        4. Vulnerability Analysis
        5. Exploitation
        6. Post Exploitation
        7. Reporting
    - Purpose: to provide both business and security service providers a common language and scope for performing penetration testing
    - PTES Technical Guidelines state tools
- OWASP WSTG
    - v4.2
    - Five phases:
        1. Before Development Begins
            - Define a systems development life cycle (SDLC)
            - Review policies and standards
            - Develop measurements, metric criteria, and ensure traceability
        2. During Definition and Design
            - Review security requirements
            - Review design and architecture
            - Create and review UML models
            - Create and review threat models
        3. During Development
            - Code walkthrough (understand code structure)
            - Code review (examine security risks)
        4. During Deployment
            - PenTest
            - Configuration management test
        5. During Maintenance and Operations
            - Conduct operational management reviews
            - Conduct periodic health checks
            - Ensure change verification
    - Purpose: to provide a framework of best practices used by pentesters all over the world
    - Active test categories:
        1. Information Gathering
        2. Configuration and Deployment Management Testing
        3. Identity Management Testing
        4. Authentication Testing
        5. Authorization Testing
        6. Session Management Testing
        7. Input Validation Testing
        8. Testing for Error Handling
        9. Testing for Weak Cryptography
        10. Business Logic Testing
        11. Client-side Testing
        12. API Testing
- MITRE ATT&CK
    - v20.1
    - Created out of the need to document adversary behaviors
    - Common use cases:
        1. Adversary Emulation
        2. Red Teaming
        3. Behavioral Analytics Development
        4. Defensive Gap Asssessment
        5. SOC Maturity Assessment
        6. Cyber Threat Intelligence Enrichment
    - Technology Domains:
        1. Enterprise
        2. Mobile
        3. ICS
    - What are the subcategories for **Gather Victim Identity Information**?
        - Credentials, Email Addresses, and Employee Names
    - Who is the Lazarus Group? How did they gather and use email addresses?
        - A North Korean State-Sponsored cyber threat group
        - The group found publicly available information and used the email addresses for phishing campaigns
## Module 1 - Continued
- Lab Environments
    - To practice skills
    - To test tools
    - Provides a space to experiment and can be reverted as needed
    - Commonly created with virtual machines (VMs) in software like VMware Workstation or Virtual Box
 - Penetration Testing Lab requirements/guidelines
    - Closed network -> controlled access to and from lab environment and restricted access to internet
    - Virtualized computing environment -> allows easy deployment and recovery
    - Realistic environment -> lab should match as closely as possible to real environment
    - Health monitoring -> must know why an error happens
    - Sufficient hardware resources -> must ensure there's enough resources
    - Multiple operating systems -> often one will be testing a finding from a different OS
    - Duplicate tools -> validating a result from a tool by utilizing multiple different ones
    - Practice targets -> to practice we need *practice targets*
- Types of tools to use in lab:
    - Network Infrastructure: traffic sniffing or manipulation, flooding network devices, or bypassing firewalls & IPSs
        - Wireless: wireless encryption crackers, de-authorizing network devices, and man-in-the-middle attacks
    - Applications: automated scanners or interception proxies
    - Server & client environments: vulnerability scanners
- Typically, one can recover a lab environment in case something breaks. But if it isn't possible then it is best to do a full backup of the system
- (Skipped lab #3 & #4)
## Module 2
- Objectives:
    1. Explain how governance, risk, compliance, and environmental factors in planning penetration testing
    2. Create a penetration test scope and plan document that addresses organizational requirements for penetration testing services
    3. Create your personal code of conduct to provide professionalism and integrity in your ethical hacking practice
- Phase: planning -> most important, clearly define scope
- <span style="color:red">Red team</span>: group of cybersecurity experts & penetration testers hired to mimic a real threat actor & reveal vulnerabilities + risks
- <span style="color:blue">Blue team</span>: security team which defends against threats (SOC analyst, computer security incident response teams [CSIRTs], information security [InfoSec] teams, etc)
- During planning one must address & understand..
    1. The target audience
    2. The rules of engagement
    3. The communication escalation path and channels
    4. The available resources and requirements
    5. The overall budget for the engagement
    6. Any *specific* disclaimers
    7. Any technical constraints
    8. The resources available for self as a pentester
> Part of being an ethical hacker or pentester is to be familiar with relevant regulations
- Regulation examples:
    + [The Payment Card Industry Data Security Standard (PCI DSS)](https://www.pcisecuritystandards.org/): aims to secure the processing of credit card payments
    + [Health Insurance Porability And Accountability Act of 1996 (HIPAA)](https://www.cdc.gov/phlp/php/resources/health-insurance-portability-and-accountability-act-of-1996-hipaa.html): created to simplify and standardize healthcare administrative processes, also protects individual's personal health information
    + [Federal Risk and Authority Management Program (FedRAMP)](https://www.fedramp.gov/): provides a standardized approach to assessment and authorization of cloud services
    > Many standards provide checklists with items to be assessed during engagements
    
    > One must also be familiar with privacy-related regulations like the **GDPR**
    
    > - There are also export control restrictions one should be aware about
    > - Wassenaar Arrangement: export control for conventional arms, dual-use goods, and technologies
    > - Certain tools, software, or hardware can be considered arms and thus be restricted or controlled
- Financial Sector:
    - Contrary to popular belief money isn't the most valuable asset of financial service institutes, instead it's actually **customer and transactional information** for they have to establish & maintain trust between itself and its community
    - Applicable regulations (just a few):
        1. Title V, Section 501(b) of the Gramm-Leach-Bliley Act (GLBA) and the corresponding interagency guidelines
        2. The Federal Financial Institutions Examination Council (FFIEC)
        3. The Federal Deposit Insurance Corporation (FDIC) Safeguards Act and Financial Institutions Letters (FILs)
        4. The New York Department of Financial Services Cybersecurity Regulation (NY DFS Cybersecurity Regulation; 23 NYCRR Part 500)
        > Compliance with regulations like NYCRR & GLBA is mandatory
    - [GLBA](https://www.ftc.gov/tips-advice/business-center/privacy-and-security/gramm-leach-bliley-act)
        - applies to institutions whose business engages significantly in financial activities (such as)
            - Check-cashing businesses
            - Payday lenders
            - Mortgage brokers
            - Nonbank lenders (i.e automobile dealers offering financial services)
            - Technology vendors providing loans
            - Educational institutions providing financial aid
            - Debt collectors
            - Real estate settlement service providers
            - Personal property or real astate appraisers
            - Retailers w/ branded credit cards
            - Professional tax preparers
            - Courier services
        - FTC enforces GLBA due to the wide range of businesses it covers
    - [NY DFS Cybersecurity Regulation](https://www.dfs.ny.gov/cybersecurity): requires applicable entities to perform security pentesting and vulnerability assessments periodically
- Healthcare Sector:
    - On 02/20/2003, the HIPAA Security Rule was published, requiring both technical and nontechnical safeguards in place to protect electronic health information
        - 02/16/2006 - the corresponding HIPAA Security Enforcement Final Rule was released
        - 2009 - Health Information Technology for Economic and Clinical Act (HITECH Act) & Breach Notification Rule
        - 2013 - Modification to HIPAA rules under the HITECH act & Genetic Information Nondiscrimination Act
    - HIPAA Security Rule focuses on protecting electronic protected health information (ePHI), which is defined as individually identifiable health information (IIHI) stored or transmitted electronically
    - HIPAA Security Rule applies to..
        - Healthcare Providers: person or organization that provides medical services
        - Health Plan: an entity which provides payment for medical services (i.e Medicaid)
        - Healthcare Clearinghouse: an entity which processes nonstandard health information into standard health information
        - Business Associates: people or organizations whose activities involve the use of PHI
    - [HHS's Cybersecurity Guidance](https://www.hhs.gov/hipaa/for-professionals/security/guidance/cybersecurity/index.html)
    - [HHS's HIPAA Security Rule Guideline](https://www.hhs.gov/hipaa/for-professionals/security/guidance/index.html)
- [Payment Card Industry Data Security Standard (PCI DSS)](https://www.pcisecuritystandards.org/)
    - To protect cardholders from personal information misuse and minimize payment card channel loss, major payment card brands formed the Payment Card Industry Security Standards Council (PCI SSC) who developed the PCI DSS
    - PCI DSS applies to any organizations and system components who handles payment card data or those that affects the security of payment card data
        - System components: any network, server, or application that is included or connected to the cardholder data environment (definition below)
        - Organizations who utilize a third party is fully responsible to ensuring the third party is compliant
        - Payment card brands have the ability to impose fines or penalties against those non-compliant with the PCI DSS
    - Terms ([full list](https://listings.pcisecuritystandards.org/documents/PCI_DSS_Glossary_v3-2.pdf)):
        - Acquirer ("merchant bank" | "acquiring bank" | "acquiring financial institute") - an entity that processes payment card transactions for merchants
        - ASV (Approved Scanning Vendor) - PCI SSC approved company which provides external vulnerability scanning services
        - Merchant - any entity which accepts payment cards of any member of the PCI SSC (can also be a service provider like ISPs)
        - PAN (Primary Account Number) - unique payment card number which identifies issuer + cardholder (up to 19 digits)
        - Payment Brand - brands like Visa, Mastercard, or Discover
        - PCI Forensic Investigator (PFI) - people trained and certified to investigate and contain information relating to cybersecurity incidents
        - Qualified Security Assessor (QSA) - individual trained and certified to carry out PCI DSS assessments
        - Service Provider - entity, which is not a payment brand, directly involved in handling cardholder data (i.e ISPs)
    - Account data = cardholder data + authentication data
        - Cardholder data:
            - Primary account number (PAN)
            - Cardholder name
            - Expiration date
            - Service code
        - Authentication data:
            - Full magetic stripe data or equivalent on chip
            - CAV2/CVC2/CVV2/CID
            - PINs/PIB Blocks
    - Cardholder data environment: people, processes, and technology which handles cardholder data or authentication data
    > - The PAN is what determines if the PCI DSS is applied
            - PCI DSS is applied if and only if PAN is stored, processed, or transmitted
            - If other (cardholder data) components are with stored, processed, or transmitted with PAN or are in the cardholder data environment then they too must be protected
            - PCI DSS states the PAN must be in encrypted format
    - Luhn algorithm/formula:
        - Created by Hans Peter Luhn in 1954
        - Industry algorithm for validating identification numbers, International Mobile Equipment Identity (IMEI) numbers, etc
        - Is based on the modulo arithmetics and digital roots
        - Utilizes modulo-10 arithmetics
    - Elements of a credit card:
        - Front:
            - Embedded microchip (contains same information as magnetic stripe)
            - PAN
            - Expiration date
            - Cardholder name
        - Back:
            - Magnetic stripe (mag stripe) (authentication & authorization stripe) 
            - CAV2/CVC2/CVV2/CID (aka security codes)
- Key Technical Elements in Regulations:
    1. Data Isolation
        - Implement seperate, isolated networks for certain purposes
    2. Password Management
        - Includes configuration management
        - States how passwords should be managed (aka password length, complexity, MFA, etc)
    3. Key Management
        - The key in cryptography is similar to the username/password in the login
        - Keys must be strong & should be easily discoverable
        - NIST SP 800-57: Recommendations for Key Management
        - [NIST's general guidance](https://csrc.nist.gov/projects/key-management/key-management-guidelines)
> **One should be aware of local restrictions & must always have clear documentation from the client**
- As part of pre-engagement one should identify testing constraints (including tool restrictions)
    - It is best to clearly communicate these constraints with appropriate stakeholders
- Legal concepts:
    - Service-level agreement (SLA): well-documented expectation or constraint related to the max/min performance measures
    - Confidentiality: how should confidential data be handled? (One must both discuss and agree on the approach)
    - Statement of work (SOW): a document that specifies activities to be performed during pentesting (can be standalone or part of MSA)
    - Master service agreement (MSA): documents used to quickly negotiate work to be performed (MSA means that same terms don't have to be renegotiated)
    - Non-disclosure agreement (NDA): what can and can't be disclosed
        - Unilateral NDA: one party discloses information to another
        - Bilateral NDA: both parties disclose information to one another
        - Multilateral NDA: >2 parties where at least 1 is disclosing information
        - All information must be kept to, and only to the parties involved
- Contracts: the **most important** document in pentesting
    - Contracts specify terms of an agreements (how much one will be paid?, what services will be performed?)
    - Contracts must be very specific and legal advice from lawyers are recommended for any contract
    - Signatures from proper signing authorities must be obtained
    - If necessary, one should be written authorization from third-parties
- Disclaimers
    - One may want to add disclaimers to both pre-engagement documentation and in the final report
    - One may specify the pentest was done on a certain date (after all, technology is always changing)
    - One may also want to specify that the pentest is only intended to provide documentation
    - Pentesting reports cannot protect against personal or business losses
    - You or your organization does not provide warrenties, representations, or legal certifications regarding applications or systems tested
    - (One may hire a lawyer as needed)
#### Lab #5 - Compliance Requirements and Local Restrictions
- Pentesting Consulting Company #1
    - Name: RAPID7
    - Site: [https://www.rapid7.com/](https://www.rapid7.com/)
    - Compliance:
        - SOC2 Type II: specifies how organizations should protect customer data
        - GDPR: privacy regulation in the EU
        - EU-US, Swiss-US, UK Extension to EU-US Data Privacy Framework: describes principles & procedures for protection of data transferred between authorities
        - AWS Security Competency: to achieve this the organization must have expertise in AWS
        - ISO 27001: specifies the establishment, implementation, maintenance, and improvement of information security management systems (ISMS)
        - ISO/IEC 42001: specifies the establishment, implementation, ... of AI management systems (AIMS)
        - C5: defines minimum requirements for secure cloud computing
    - Knowledge resources
        - Blog
        - Webinars
        - Resource library
        - Cybersecurity fundamentals
        - Vulnerability & exploit DB
        - Threat research
        - Product documentations & extensions
    - Customers (3):
        1. British Land
        2. AAA
        3. MODINE
    - Awards/Recognitions:
        - CRN's Security 100 (2026)
        - The Stevie Awards (2026)
        - Best Places to Work (2026)
        - Greatest Workplaces for Culture, Belonging and Community (2026)
        - #6 Best Places to Work by BBJ (2025)
        - Top Score of 100 in Corporate Equality Index (2025)
        - Development Team of the Year (2025)
        - Cybersecurity Team of the Year (2025)
        - Managed Security Aware (2025)
- Pentesting Consulting Company #2
    - Name: Cobalt
    - Site: [https://www.cobalt.io/](https://www.cobalt.io/)
    - Compliance:
        - SOC 2 Type II
        - ISO 27001:2022
        - CREST: specifies standards for "Cyber Assurance", "Cyber Threat Intelligence", "Incident Exercising", "Incident Response", "Penetration Testing", etc
        - CSA STAR Level 1: species an industry accepted way to document security controls in cloud
    - Knowledge resources
        - Resource library
        - Blog
        - Demo center
        - Webinars
        - Learning center
        - Pentesting reports
        - Policies
        - Privacy documentatino
    - Customers (3):
        1. Audiomob
        2. Quinyx
        3. GRIDTECH STARTUP
    - Awards/Recognitions:
        - Leader in GigaOm Radar for Penetration Testing
        - Intellyx recognized disruptive, enterprise-relevant technology vendor
        - Pentesting Solution of the Year (2025)
        - Winner in Continous Exposure Management
        - Global InfoSec Awards Recipient
        - ...
- Pentesting Consulting Company #3
    - Name: Fortra
    - Site: [https://www.fortra.com/](https://www.fortra.com/)
    - Compliance:
        - GDPR: EU Privacy Regulations
        - HIPAA: standardizes health administrative processes and specifies handling of electronic health data
        - PCI DSS: international standard for handling of payment card data
        - EPMS: Australian specification for email communications
        - FISMA: requires federal agencies to develop, document, and maintain information security programs which protect agency information and systems
        - ISO/IEC 27001
        - NERC CIP: specifies mandatory security requirements for registered entities that utilize Bulk Eletric Systems (BES)
        - PDP Law: Indonesia's first data protection law which balances individuals' rights with organizations **legitmate** needs
        - ... (there's like 4 more pages)
    - Knowledge resources:
        - Blog
        - Webinars
        - Datasheets
        - Guides
        - Vulnerability research
        - Advisories
        - [Glossary](https://www.fortra.com/glossary)
    - Customers (3):
        1. Uber
        2. Ebay
        3. Apple
    - Awards/Recognitions:
        - Cybersecurity Excellence Awards - Best Data Security Company (2026)
        - Fortra Brand Protection rated "High Performer" (2026)
        - GoAnywhere MFT rated "Leader" (2026)
        - GoAnywhere MFT rated "CHAMPION" (on SoftwareReviews)
- Companies follow compliance frameworks imposed by other countries. Failure to do so will result in a ban applied to the company by the country
## Module 2 - Continued
- Rule of engagement document: specifies what, where, when, and how a security penetration testing engagement should be conducted
    - Both you and client have to agree on the elements of the engagement
    - Elements include:
        - Testing timeline
        - Location of testing
        - Time window of the testing
        - Preferred method of communication
        - Security controls which may detect or prevent testing
        - IP addresses or networks where testing will begin
        - Types of tests allowed & disallowed
- Timelines ("when") are often created with Gantt charts and work breakdown structures (WBS)
- Scoping
    - One of the most important elements of pre-engagement tasks
    - One has to identify and document all systems, applications, and networks which are tested & determine if there exsits any specific requirements or qualifications for the test
    - Broader scope = more skills & requirements needed
    - Scope & documents should specify what type of network is to be tested
- Types of application programming interfaces (APIs)
    - (One may be hired to assess applications which uses different APIs)
    - > Having a good reference of what a specific API supports can be very useful
    - [Simple Object Access Protocol (SOAP)](https://www.w3.org/TR/soap/)
        - Relies on XML & related schemas
        - XML-based specifications are managed by XML Schema Definition (XSD) documents
    - [Swagger (OpenAPI)](https://swagger.io/)
        - A modern framework of API documentation and development (now the basis of [OpenAPI Specification [OAS]](https://github.com/OAI/OpenAPI-Specification))
            - Used in representional state transfer (REST) APIs (REST or RESTful APIs are the most common today)
    - [Web Services Description Language (WSDL)](https://www.w3.org/TR/wsdl20-primer/)
        - XML-based
        - Used to document the functionality of the application
    - [GraphQL](https://graphql.org/learn/)
        - Query language for APIs
        - Server-side runtime for executing queries
    - [Web Application Description Language (WADL)](https://www.w3.org/submissions/wadl/)
        - XML-based
        - Used to describe an application
- Support resources (one may recieve from client):
    1. Software development kit (SDK) or devkit
        - A collection of software development tools that can interact with and deploy frameworks, OSs, or hardware platforms
        - SDKs help pentesters understand specialized applications and hardware platforms used by the organization
    2. Source code access
    3. System and network diagrams
- **Very important** to.. 
    1. Document the physical location of where pentesting will be done
    2. Document Domain Name System (DNS) fully qualified domain names (FQDNs) of applications and assets allowed
    3. agree and understand whether the test is to demonstrate an external or internal attacker
    4. Clearly document external & internal targets and scope
- A pentester must be familiar with any restrictions imposed by third-parties as applications can be hosted in a variety of places
- Scope creep (*aka* kitchen sink syndrome *aka* requirement creep *aka* function creep): the uncontrolled growth of a project's scope
- Scope creep happens when there is..
    1. Poor change management in an engagement
    2. Ineffective identification of technical and nontechnical requirements
    3. Poor commnunication
    - (e.g "a client is satified with current work and may ask for you to perform additional testing")
- If engaged with a client after a require for proposal (RFP) & additional work is required outside of the RFP or SOW then ask for a new SOW
- One must understand the target audience for a penetration testing report
- One must understand the subjects, business units, and others that will be assessed by a penetration testing engagement
> Time management: a very important aspect of organizing and allocating time to complete different tasks
(Personally I'd rather plan tasks + steps & do them in order than to be "allocating time" for each task)
- Questions for understanding target audience:
    1. What is the entity’s or individual’s need for the report?
    2. What is the position of the individual who will be the primary recipient of the report within the organization?
    3. What is the main purpose and goal of the penetration testing engagement and ultimately the purpose of the report?
    4. What is the individual’s or business unit’s responsibility and authority to make decisions based on your findings?
    5. Who will the report be addressed to–for example, the information security manager (ISM), chief information security officer (CISO), chief information officer (CIO), chief technical officer (CTO), technical teams, and so on?
    6.  Who will have access to the report, which may contain sensitive information that should be protected, and whether access will be provided on a need-to-know basis? 
- Questions for documenting contact info:
    1. What is the contact information for all relevant stakeholders?
    2. How will you communicate with the stakeholders?
    3. How often do you need to interact with the stakeholders?
    4. Who are the individuals you can contact at any time if an emergency arises?
- One should also ask for a method of secure bulk data transfer or storage
- One should also exchange PGP or S/MIME keys for secure email exchange
- Questions regarding budget & return on investment (ROI)
    - From client:
        1. How do I explain the overall cost of penetration testing to my boss?
        2. Why do we need penetration testing if we have all these security technical and nontechnical controls in place?
        3. How do I build in penetration testing as a success factor?
        4. Can I do it myself?
        5. How do I calculate the ROI for the penetration testing engagement?
    - Additional:
        1. How do I account for all items of the penetration testing engagement to avoid going over budget?
        2. How do I do pricing?
        3. How can I clearly show ROI to my client?
- It is important for both client & pentester to understand that pentesting itself won't guarantee the overall security of a company
- Pentesters need to implement clear & achievable strategies for mitigating vulnerabilities found
- Strategies: unknown & known
    - Unknown-Environment Testing
        - Black Box
        - Limited info
        - Allows for defense exercises to take place
    - Known-Environment Testing
        - White Box
        - Lots of info
        - Goal is to identify as many vulnerabilities as possible
#### Lab #6 - Pre-Engagement Scope and Planning
- Topology
![topology](./images/topology.png)
- Addressing Table - Data Center

| Servers | VLAN | IP Address | Subnets |
|---|---|---|---|
| Administration | 2-5 | 172.24.1.0/24 | (4) 255.255.255.192 |
| Amazon Support | 10-25 | 172.25.0.0/16 | (11) 255.255.252.0 |
| Operations | 50-55 | 172.26.0.0/21 | (5) 255.255.255.0 |
| Logistics | 80-85 | 172.27.0.0/21 | (5) 255.255.255.0 |
| Management | 100-110 | 172.30.0.0/16 | various as needed |

- Addressing Table - LAN

| Department | VLAN | IP Address | Subnet Mask |
|---|---|---|---|
| Administration | 120 | 172.16.1.0 | 255.255.255.0 |
| Finance | 130 | 172.16.4.0 | 255.255.255.0 |
| Information Technology | 140 | 172.16.8.0 | 255.255.255.0 |
| Warehouse | 150 | 172.16.12.0 | 255.255.255.0 |
| Customer Service | 160 | 172.16.16.0 | 255.255.255.0 |
| Shipping | 170 | 172.16.20.0 | 255.255.255.0 |

- Background/Scenerio
    - Primarily an online retail enterprise
    - Customer-facing sites are hosted on Amazon
    - Internal services are handled internally
    - Local data center in Houston (which supports manufacturing and warehouse facilities)
    - 25 servers in 3 clusters (administration, operation, and logistics + a cluster to support their Amazon storefront)
        - Remote access is through SSL or IPsec VPN
    - 2 ISP to connect w/ internet, 1 is primarily for communication with Amazon
    - Is concerned with ransomware attack targeting production inventory system
    - Systems supporting warehouse & shipping exist in the data center under operations & logistics clusters
            - Access to systems is restricted to admin staff, IT, and inventory control clerks
            - Inventory control systems is supported by Microsoft SQL Server DB
                - SQL DB is housed on a seperate SAN that is connected to warehouse & production
    - **No testing on datacenter clusters w/ Amazon storefront data (identified in diagram) & inventory**
    - **We need to test security controls to ensure that an attack who obtains end-user account and a computer within the warehouse cannot obtain administrator to any servers or DB**
        - Testing should include checking whether services & software are up-to-date w/ no known vulnerability
    - We recieve internal access through isolated VLAN within the IT department to perform testing
    - There exists a firewall within integrated IDS seperating data center from LAN
        - Within the data center, each server has it's own local firewall
        - Internal DNS provided by Microsoft AD services
        - External DNS is a Linux server in a seperate DMZ
        - External access to operations & logistics clusters are limited to employees w/ a VPN
        - No HTTP access to clusters
        - Servers in operations & logistics don't get internet access except to perform automatic updates
    - We recieve a developmental MSSQL Server mirrored of the actual data base to test on
    - Disruptions should be kept to minimum
        - Testing should start during normal maintenance windows
        - 2AM-6AM Friday, Saturday, and Sunday
        - Non-disruptive tests may be ran during business hours
    - Limited personnel will know of the test (only IT director and staff responsible for monitoring operations & logistics systems)
    - We are provided with a list of emails as they are worried about successful social engineering attacks
    - Engagement will begin two weeks from contract signing and a final report is expected within 60 days
    - Primary contacts: IT director, warehouse manager, and operations manager
    - Schedule a weekly update report and teleconference to inform them on progress and interim findings
- Scope Worksheet (PT1):
    1. What are the client's biggest security concerns? **Ransomware attacks targeting producting inventory systems**
    2. What specific server clusters, network address ranges, or applications should be tested? **MSSQL Server DB, operations (172.26.0.0/21)& logistics (172.27.0.0/21) clusters**
    3. What specific server clusters, network address ranges, or applications should explicitly NOT be tested? **Amazon Support services (172.25.0.0/16), Adminstration cluster (172.24.1.0/24), LAN addresses**
    4. Will the test be performed against a live production environment or a test environment? **Both, DB testing is on test & rest is on production**
    5. Will the penetration test include internal network testing? If so, how will access be obtained? **Yes, access is given to us through an isolated VLAN**
    6. Are client/end-user systems included in the scope? If so, how may clients will be leveraged? **No**
    7. Is social engineering permitted? If so, is it limited? **Yes, but it's limited to warehouse & operations staff**
    8. Are Denial of Service and other disruptive attacks allowed? If so, are there limits to when disruptive tests can be performed? **Yes, limited to maintenance windows**
    9. Are employees aware of the testing and the timeframe when it will occur? **Only some employees**
    10. Where is the client data center physically located? **Houston**
- Determine ROE (PT2)
    - Testing Timeline : **start in two weeks, report within 60 days**
    - Location of Testing : **houston data center**
    - Time windows for testing (times of day) : **disruptive tests - 2am to 6am on Friday, Saturday, and Sunday, Normal tests - Business hours** 
    - Preferred method of communication : **teleconference & weekly update reports**
    - Security controls which could possible detect or prevent testing : **firewalls within integrated IDS, local firewalls on every server**
    - Sensitive data handling : **signed NDA**
    - IP address or networks where testing will originate : **starts in an isolated VLAN within IT department**
    - Allowed & disallowed tests: **allowed to test operations & logistics clusters, and test MSSQL Server duplicate - not allowed to test admin & Amazon clusters + LAN networks. Social engineering is limited to certain individuals**
    - Client contacts : IT director, warehouse manager, operations manager
#### Lab #7 - Create a Pentesting Agreement
1. Research pentesting contracts, SoW, and agreements
    - [Scott + Scott LLP](https://scottandscottllp.com/wp-content/uploads/2024/01/Service-Attachment-for-Penetration-Testing.pdf)
    - [Eyecon](https://arhmfaculty.github.io/Portfolio/documents/PenTesting%20Agreement.pdf)
    - [Maryland Department of Information Technology](https://doit.maryland.gov/services/cybersecurity/Documents/DoIT_Service_Agreement_Cybersecurity_Assessments_Penetration_Testing_1_2025.pdf)
    - [IWEBBS LLC](https://www.cyberstalin.com/wp-content/uploads/2024/07/Penetration-Testing-Agreement.pdf)
2. Develop a pentesting agreement
    - Parties:
        - This contract is between Pentesting LLC (hereinafter referred to as the "Provider") and Jimbob Fishing (hereinafter referred to as the "client") for the pentesting services provided by Provider
    - Scope of work:
        - The Provider will conduct penetration testing on WebApps and any additional agreed components detailed in a seperate document. Utilizing methodologies which include (and not limited to): SQLi Attacks, XSS, CSRF, etc. At the end of testing, the Provider will provide the Client with a final report
        - The Client will provide a secure, isolated environment and any dummy logins for testing purposes
    - The client agrees to:
        - Inform appropriate employees as to allow pentesting to continue without interruption
        - Provide access to worksite at agreed times
        - Provide, at agreed times, ID badges, security clearance, parking, etc
        - Provide methods of communication
    - Timeframe:
        - Penetration testing will begin two weeks after signing of contract
        - Each week the Provider will provide the Client with weekly reports on progress and findings
        - The Client should expect a final report within 70 days of starting
    - Fees, billing, and payment details
        - Payment shall be made in full up front
    - Termination of contract
        - By the Client: if Provider fails to deliver weekly reports or Provider is unable to perform business operations
        - By the Provider: if Provider chooses to terminate contract then all payment shall be refunded to Client
        - Mutually: If both parties agree to terminate the contract
3. Bonus - List Additional Sections
    1. Exclusions
    2. Disclaimer
    3. Governing Law
    4. Liability
    5. Confidentiality
## Module 2 - Continued
- Terms
    1. Background checks for penetration testing teams
        - A client may request teams undergo background checks. Organizations may request these to feel more comfortable with the teams or to ensure that the testers has appropriate credentials to secure their systems
    2. Adherence to the specific scope of engagement
        - Organizations may create a "allow list" and "deny list"
        - "allow list": a list of applications, services, and networks that are in scope and should be tested
        - "deny list": a list of applications, services, and entworks that are not in scope and shouldn't be tested
        - Critical rules one must always obey
    3. Identification of criminal activity and immediate reporting of breaches/criminal activities
        - Sometimes one may find an attacker who had already compromised the systems of the client. In this case, we identify the attacker and report them immediately
    4. Limiting the use of tools to a particular engagement
        - Certain engagements may disallow the use of certain tools, for legal reasons or due to the nature of those tools (which could break something)
    5. Limiting invasiveness based on scope
        - After the scope of agreed upon, the penetration tester could perform active or passive reconnaissance to identify targets
        - Some tools may be extremely disruptive to the clients system. One should always limit the verbosity and invasiveness of test and tools based on scope
    6. Confidentiality of data/information
        - Findings of a penetration test must be protected and kept confidential
        - Findings leaked may cause lots of damage to client in the wrong hands
    7. Risks to the professional
        - If one doesn't adhere to best practices and laws then they may be subject to fees or fines and even criminal charges
        - Companies and individuals conducting professional penetration testing often have at least a general business liability insurance
        - One needs to know about the risks to your business and best way to protect against them
> A good cybersecurity governance program examines an organization's environment, operations, culture, and threat landscape
- In order to have a strong cybersecurity program, we need to ensure that business objectives take into account risk tolerance and policies are enforced and adopted
    - Risk tolerance: is how much undesirable outcome a risk-take is willing to take for potential rewards
    - Risk-taking can be beneficial and is often necessary for advancement
    - Risk management: the process of determining risk tolerance, calculating the current level of risk (risk assessment), accepting the level of risk (risk acceptance), or taking steps to reduce it (risk mitigation)
#### Lab #8 - Personal Code of Conduct
1. Research utiliarian ethics
    - Take actions which leads to the greatest good for the greatest number
2. Research the rights approach to ethical decision making.
    - Idea that we have to take in consideration how the action affects the rights of people
3. Research the common good approach to ethical decision making
    - Actions taken should have a shared benefits across everyone in the community
4. Research the fairness or justice approach to ethical decision making
    - Actiosn taken should be fair & equal to everyone
5. Research code of ethics (make list of 10 from most important to least)
    1. Avoid harm
    2. Treat information stored on the computer as seriously as written or spoken words.
    3. Respect privacy
    4. Honor confidentiality
    5. Respect the rights of others
    6. Respect people's works
    7. Be honest & trustworthy
    8. Comply with laws (includes doing no harm with computers)
    9. Respect the rights of people
    10. Foster a safe community
    
6. Create own code of ethics (make list of 10 from most important to least)
    1. I will not use the computer for harm
    2. I will respect people's privacy
    3. I will honor confidentiality
    4. I will comply will laws
    5. I will respect the works of others (and thus not plagarise it) 
    6. I will be honest & trustworthy
    7. I will not use another persons computer without prior permission
    8. I will respect the rights of others
    9. I will treat information on a computer as if it were written or spoken
    10. I will consider the consequences of actions
7. Is there a cybersecurity incident that you know of in which a company was accused of acting unethically? If not, search the internet for an example of this. Explain.
    - I don't know of an incident, but upon research I found that companies Unisys, Avaya, Check Point, and Mimecast downsized the threat of an existing attacker in their clients systems. Describing the attacker as "hypothetical" or had accessed limited amounts of information despite knowing more.
8. Based on your list of code of ethics, what is the most challenging item in your list to follow?
    - #10, takes time buts that's really it
