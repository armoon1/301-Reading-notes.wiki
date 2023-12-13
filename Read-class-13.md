### What exactly is “Active Directory” and are the key services it provides?
- Active Directory (AD) is Microsoft’s directory and service for Windows domain networks and made up of a number of different directory services, including: 
- Active Directory Domain Services
- Active Directory Lightweight Directory Services
- Active Directory Certificate Services
- Active Directory Federation Services
- Active Directory Rights Management Services
### What are the differences between a domain, forest, and tree in Active Directory?
- A domain is a collection of objects (e.g. users, devices) that share the same Active Directory database. A domain is identified by a DNS name like company.com.
- A tree is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com).
- A forest is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.
### How can objects (e.g. users, devices) within a domain be grouped?
- Objects within a domain can be grouped into organizational units (OUs) to simplify administration and policy management. Administrators can create arbitrary organizational units to mirror functional, geographical, or business structures, and then apply group policies to OUs to simplify administration. OUs also make it easier to delegate control over resources to various administrators.
### Explain the benefits of Active Directory, as you would to a family member.
- AD like sn address book at your computer networks that keeps track of each family member's login details, permissions, and shared resources, ensuring a secure and efficient way for everyone to access.
### Things I want to know more about
- Active Directory
(*) source: https://www.cyberark.com/what-is/active-directory/
