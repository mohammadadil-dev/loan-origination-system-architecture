# Loan Origination Flow

```mermaid
sequenceDiagram

participant Customer
participant Gateway
participant LoanService
participant EligibilityService
participant ContractService
participant PaymentService
participant NotificationService

Customer->>Gateway: Submit loan application
Gateway->>LoanService: Create application

LoanService->>EligibilityService: Check eligibility
EligibilityService-->>LoanService: Eligibility approved

LoanService-->>Customer: Show loan offer
Customer->>LoanService: Accept offer

LoanService->>ContractService: Generate contract
ContractService-->>Customer: Send contract for signature

Customer->>ContractService: Sign contract
ContractService->>PaymentService: Initiate disbursement

PaymentService-->>LoanService: Disbursement completed
LoanService->>NotificationService: Notify customer
```
