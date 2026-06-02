# System Architecture

```mermaid
flowchart TD

A[Customer App]
--> B[API Gateway]

B --> C[Customer Service]
B --> D[Loan Service]
B --> E[Eligibility Service]
B --> F[Contract Service]
B --> G[Payment Service]

C --> CDB[(Customer DB)]
D --> LDB[(Loan DB)]
E --> EDB[(Eligibility DB)]
F --> FDB[(Contract DB)]
G --> PDB[(Payment DB)]

D --> K[Kafka Broker]
E --> K
F --> K
G --> K

K --> H[Notification Service]
K --> I[Audit Service]

E --> X[Risk Engine]
E --> Y[Credit Bureau]
F --> Z[Digital Signature Provider]
G --> W[Bank / Payment Gateway]
```
