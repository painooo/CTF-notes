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
