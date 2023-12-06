### Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
- AAA (Authentication, Authorization, Accounting) imagine you are a federal employee and you finger print let you in the building so you are authentiated through your biometric and you are allowed to enter the buildong (authorization), inside the building you can use ammentiies, vending machines, and ... but you are also responsible for what you are using or consuming (accounting)
### What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
- If happens, the administrator should mention using the local database of the device as a backup.
### What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
            +-------------------+
            |    User Device    |
            +-------------------+
                      |
                      |
            +-------------------+
            |       NAS         |
            |(Network Access    |
            |      Server)      |
            +-------------------+
                      |
                      |  (1) RADIUS
                      v
            +-------------------+
            |      ACS Server   |
            |(Authentication,   |
            | Authorization,    |
            |    Accounting)    |
            +-------------------+
                      |
                      |  (2) RADIUS
                      v
            +-------------------+
            |   Authentication  |
            |      Decision      |
            |    Authorization   |
            |    Accounting      |
            +-------------------+
                      |
                      |  (3) Result
                      v
            +-------------------+
            |   NAS Enforcement  |
            |                   |
            |                   |
            +-------------------+
                      |
                      |
            +-------------------+
            |   Network Access  |
            |       Granted     |
            +-------------------+

(*) source: https://chat.openai.com/c/225914bb-890e-4e32-ac28-c034642fba10
***
### What are the benefits of using RADIUS for authentication and authorization?
- RADIUS (Remote Authentication Dial-In User Service) is a client-server protocol and software that enables remote access servers to communicate with a central server to authenticate dial-in users and authorize their access to the requested system or service.
(*) source: https://archive.is/27Y19#selection-871.0-871.257
### What is RADIUS and what does it stand for?
- Remote Authentication Dial-In User Service
### Research: What encryption algorithms does RADIUS use?
- RADIUS itself does not dictate encryption algorithms, as it relies on the underlying transport layer security. However, RADIUS over TLS or RADIUS over DTLS can be employed to secure communication, with encryption algorithms like AES used in conjunction with TLS for confidentiality.
(*) source: https://chat.openai.com/c/225914bb-890e-4e32-ac28-c034642fba10
### Things I want to know more about:
- AAA, RADIUS






