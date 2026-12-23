# Enterprise-Kerberos-Authentication-Secure-Identity-Management-Implementation

A practical implementation of Kerberos-based authentication in Windows Server 2019 Active Directory Domain Services (AD DS), demonstrating ticket-based authentication, Key Distribution Center (KDC) functionality, Service Principal Name (SPN) management, authentication validation, and secure access to domain resources.



# Security Objective:
Implement Kerberos-based authentication in Windows Server 2019 AD DS to ensure secure identity verification, ticket-based authentication, and controlled access to domain resources.

# Business Impact: 
Strengthens enterprise identity security, reduces credential exposure, and improves secure access to organisational IT resources.

# Security Risks Addressed:
Mitigates risks associated with credential interception, unauthorised access, service impersonation, ticket replay attacks, and SPN misconfiguration.


# Program Walk-Through:

<p align="center">
Kerberos configuration: <br/>

 <br />
<br />

KDC service running. 

<img src="https://i.imgur.com/xHsY4E2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
DNS Kerberos SRV records
<br />
<br />
Security objective: Demonstrates that domain clients can discover Kerberos services through DNS.
<img src="https://i.imgur.com/6OyixJL.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos Group Policy
<br />
<br />
Security objective: Demonstrates centralized authentication policy management.
<img src="https://i.imgur.com/N2y6i84.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos encryption configuration
<br />
<br />
Security objective: Demonstrates awareness of cryptographic protection for Kerberos tickets.
<img src="https://i.imgur.com/YiOfVTD.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Service Principal Names (SPNs)
<br />
<br />
Security objective: Demonstrates service identity registration for Kerberos authentication.
<img src="https://i.imgur.com/P0L9TPl.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos Ticket Granting Ticket (TGT)
<br />
<br />
Security objective: Demonstrates service-level Kerberos authentication
<img src="https://i.imgur.com/Bq8eAQO.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos authentication events
<br />
<br />
Security objective: Demonstrates authentication monitoring and auditing.
<img src="https://i.imgur.com/BKsOVMP.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


</p>
