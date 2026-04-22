# Banking System - Testing Documentation

## Project Overview

This is a comprehensive testing suite for a Banking System application built in Java. The project uses **JUnit 5 (Jupiter)** framework with **Maven** for build management and test execution.

## Testing Framework & Tools

- **Framework**: JUnit 5 (Jupiter)
- **Build Tool**: Maven
- **Java Version**: 11
- **Test Runner**: JUnit Platform Suite
- **Test Reports**: Maven Surefire with XML reporting

## Types of Testing Performed

### 1. **Unit Testing**

Individual test classes that focus on testing specific components in isolation:

- **AccountTest.java**
  - Tests account creation, validation, and balance operations
  - Tests transaction additions and account type verification
  - Tests account-related edge cases

- **BankTest.java**
  - Tests bank operations and account management
  - Tests deposit, withdrawal, and transfer fund operations
  - Tests loan management and reminders
  - Tests customer operations within the bank

- **CustomerTest.java**
  - Tests customer registration and profile management
  - Tests customer data validation and retrieval

- **LoanTest.java**
  - Tests loan creation and validation
  - Tests loan calculations and interest computation
  - Tests loan payment processing
  - Tests loan status tracking and updates

- **PaymentTest.java**
  - Tests payment application and processing
  - Tests payment status setting and updates

- **TransactionTest.java**
  - Tests transaction creation and validation
  - Tests transaction details and processing
  - Tests transaction scenarios and edge cases

### 2. **Integration Testing via Test Suites**

Grouped test suites that test the interaction between multiple components:

#### **AccountManagementSuite**

Comprehensive testing of account-related operations:

- Account creation and validation
- Customer account linking
- Transaction history management
- Deposit and withdrawal operations
- Fund transfer operations

#### **CustomerManagementSuite**

End-to-end testing of customer lifecycle:

- Customer registration and profile management
- Login and authentication operations
- Customer operations within the banking system

#### **LoanManagementSuite**

Complete loan lifecycle testing:

- Loan creation and initialization tests
- Loan calculation and interest computation
- Loan payment processing
- Loan status management
- Payment application and tracking

#### **FinancialOperationSuite**

Broad financial operations testing covering:

- All account operations (deposits, withdrawals, transfers)
- Loan management and reminders
- Payment processing and application
- Transaction processing and tracking
- Comprehensive interaction between all financial components

#### **SecurityAndAuthorizationSuite**

Security-focused testing including:

- Customer login and authentication
- Authorization checks
- Transaction validation
- Payment status verification
- Secure transaction processing scenarios

### 3. **Test Categories by Functionality**

#### Account Operations

- Account creation with valid/invalid balance
- Account type management
- Balance tracking and updates
- Account linking to customers

#### Customer Management

- Customer registration and profile creation
- Data validation (ID, phone, email)
- Account linking and management

#### Financial Transactions

- Deposit operations
- Withdrawal operations
- Fund transfers between accounts
- Transaction history tracking

#### Loan Management

- Loan creation and approval
- Loan calculations (interest, EMI)
- Loan payment processing
- Loan status updates and reminders

#### Payment Processing

- Payment creation and validation
- Payment status management
- Payment application to accounts/loans

#### Security & Authentication

- Login credential validation
- Authentication mechanisms
- Authorization for operations
- Transaction security

## Project Structure

```
src/
├── main/java/BankingSystem/
│   ├── Account.java
│   ├── Bank.java
│   ├── Customer.java
│   ├── Loan.java
│   ├── Payment.java
│   └── Transaction.java
└── test/java/BankingSystem/
    ├── AccountTest.java
    ├── BankTest.java
    ├── CustomerTest.java
    ├── LoanTest.java
    ├── PaymentTest.java
    ├── TransactionTest.java
    ├── AccountManagementSuite.java
    ├── CustomerManagementSuite.java
    ├── LoanManagementSuite.java
    ├── FinancialOperationSuite.java
    └── SecurityAndAuthorizationSuite.java
```

## Running Tests

### Run All Tests

```bash
mvn test
```

### Run Specific Test Suite

```bash
mvn test -Dtest=AccountManagementSuite
mvn test -Dtest=CustomerManagementSuite
mvn test -Dtest=LoanManagementSuite
mvn test -Dtest=FinancialOperationSuite
mvn test -Dtest=SecurityAndAuthorizationSuite
```

### Run Specific Test Class

```bash
mvn test -Dtest=AccountTest
mvn test -Dtest=CustomerTest
mvn test -Dtest=LoanTest
```

## Test Coverage Areas

| Module      | Test Class      | Test Suite                                             | Focus                                    |
| ----------- | --------------- | ------------------------------------------------------ | ---------------------------------------- |
| Account     | AccountTest     | AccountManagementSuite, FinancialOperationSuite        | Creation, transactions, validation       |
| Customer    | CustomerTest    | CustomerManagementSuite, SecurityAndAuthorizationSuite | Registration, authentication, profile    |
| Loan        | LoanTest        | LoanManagementSuite, FinancialOperationSuite           | Creation, calculations, payments, status |
| Payment     | PaymentTest     | LoanManagementSuite, FinancialOperationSuite           | Application, status, processing          |
| Transaction | TransactionTest | AccountManagementSuite, FinancialOperationSuite        | Processing, validation, details          |
| Bank        | BankTest        | All Suites                                             | Operations, management, coordination     |

## Test Annotations & Features Used

- `@Test` - Marks test methods
- `@DisplayName` - Provides descriptive names for tests
- `@BeforeEach` - Setup before each test
- `@AfterEach` - Cleanup after each test
- `@Suite` - Marks test suite classes
- `@SelectClasses` - Selects specific test classes for suite
- Assertions: `assertEquals()`, `assertNotNull()`, `assertTrue()`, `assertFalse()`, etc.
