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
