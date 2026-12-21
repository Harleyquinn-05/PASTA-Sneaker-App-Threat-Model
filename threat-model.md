# PASTA Threat Model: Sneaker Marketplace Mobile App

## Scope and assumptions
This exercise models a mobile application for sneaker enthusiasts and collectors. Users can sign up, log in, browse sneakers for sale, message sellers, rate sellers, and complete purchases using multiple payment options. The model is based on the course scenario and its sample data-flow and attack-tree diagrams. Detailed implementation architecture was not provided, so the components below are illustrative.

## Stage I — Define business and security objectives

1. **Connect buyers and sellers:** Enable users to register, authenticate, browse listings, communicate with sellers, and rate seller service.
2. **Support clear and efficient sales:** Provide a quick checkout process with multiple payment options and reliable transaction processing.
3. **Protect customer information and meet obligations:** Maintain user privacy and handle payment information responsibly to reduce legal and reputational risk.

## Stage II — Define the technical scope

### Technologies and security requirements
- **API:** Authenticate and authorize API requests; validate inputs; restrict access to user and listing data.
- **PKI / RSA:** Use trusted certificates and secure key exchange as part of protected communications.
- **AES:** Encrypt sensitive data at rest where appropriate; protect and rotate encryption keys.
- **SHA-256:** Use for suitable integrity/hash purposes. It is not encryption and should not be used alone for password storage.
- **SQL database:** Store and query sneaker listings, seller details, and relevant transaction records; use least-privilege database accounts and parameterized queries.

### Technology prioritized (SQL) — 50 words
I would prioritize the SQL database first because the app relies on it to retrieve sneaker listings, seller information, and data needed during purchases. Database queries are a direct path to sensitive records. If input is handled unsafely, SQL injection could expose or alter data, disrupt transactions, or affect data integrity.

## Stage III — Decompose the application

### Illustrative data-flow diagram
```mermaid
flowchart LR
    U[Buyer / Seller] -->|Sign-up, login, search, messages, purchase requests| M[Mobile App]
    M -->|HTTPS API requests| API[API Layer]
    API -->|Validated and authorized queries| S[Application Services]
    S -->|SQL queries| DB[(Marketplace Database)]
    DB -->|Listings, seller data, relevant records| S
    S -->|Search results, account data, messages/status| API
    API -->|HTTPS responses| M
    M -->|Results and status| U
    S -->|Tokenized payment request| PG[Third-party Payment Provider]
    PG -->|Payment result| S
```

### Data requiring protection
- Account identifiers and authentication credentials
- Buyer/seller profile information and direct messages
- Listing information and seller ratings
- Purchase and payment status; payment data handled by the payment provider

### Security observations
- Protect API traffic with TLS.
- Authenticate users and authorize every sensitive action.
- Validate and constrain user input before it reaches services or database queries.
- Minimize collection and retention of sensitive data.

## Stage IV — Threat analysis

1. **External threat — account takeover / session hijacking:** An attacker could use stolen or weak credentials, phishing, or an exposed session token to access a user account, private messages, or perform unauthorized actions.
2. **Internal threat — insider misuse:** An employee or contractor with excessive access could intentionally or accidentally view, disclose, or modify customer or transaction information.

## Stage V — Vulnerability analysis

1. **SQL injection:** Database access code that builds SQL statements by concatenating user-controlled input instead of using parameterized queries could allow unauthorized data access or modification.
2. **Weak authentication and session management:** Weak login credentials, insufficient protections against credential attacks, or poorly protected session tokens could enable account takeover or session hijacking.

These are potential vulnerabilities in the modeled system; the scenario does not establish that they exist in an actual application.

## Stage VI — Attack modeling

### Sample attack tree: compromise user data
```mermaid
flowchart TD
    GOAL[Compromise user data]
    GOAL --> SQL[SQL injection]
    GOAL --> SESSION[Session hijacking]
    SQL --> PREP[Lack of prepared / parameterized statements]
    SESSION --> CREDS[Weak login credentials or session protection]
```

The branches are illustrative attack paths aligned with the course sample. Real attack trees would include more branches and system-specific details.

## Stage VII — Risk analysis and impact: security controls

1. **Parameterized queries / prepared statements:** Prevent user-supplied input from being interpreted as SQL commands.
2. **Strong authentication and secure session management:** Require strong passwords, rate-limit login attempts, consider MFA, and protect session tokens (secure storage, expiration, rotation, and invalidation).
3. **Encryption in transit and at rest:** Use TLS for communications and AES-based encryption for appropriate sensitive stored data; manage keys securely. Use a payment provider and tokenization rather than retaining raw card data when possible.
4. **Least privilege, access control, and security monitoring:** Restrict employee and service access by role; record security-relevant events; monitor logs for suspicious access and account activity.

## Summary
The PASTA exercise highlights how the marketplace's core business functions—accounts, listing search, messaging, ratings, and checkout—depend on protecting user data and database operations. SQL injection and account/session compromise are two important modeled risks. Secure query handling, strong authentication, encryption, and least-privilege monitoring provide practical defense-in-depth.

## References
- Course-provided PASTA worksheet and scenario
- Course-provided sample data-flow diagram
- Course-provided sample attack tree
- OWASP guidance on common web application vulnerabilities (for further study)
