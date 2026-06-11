# Bank Application 

A console-based banking application built in Java that simulates core banking operations such as account management, deposits, withdrawals, and money transfers while applying object-oriented programming principles.

## Overview

This project was developed to practice software design, object-oriented programming, and clean code principles in a realistic banking scenario.

The application provides a simplified banking system where users can:

- Create and manage bank accounts
- Deposit and withdraw funds
- Transfer money between accounts
- View account information
- Track account balances
- Validate banking operations

## Features

### Account Management
- Create new accounts
- Store customer information
- Unique account identification

### Transactions
- Deposits
- Withdrawals
- Balance updates
- Transaction validation

### Fund Transfers
- Transfer money between accounts
- Balance verification before transfer
- Secure transaction handling

### Error Handling
- Invalid account detection
- Insufficient balance protection
- Input validation

## Technologies

- Java
- Object-Oriented Programming (OOP)
- Collections Framework
- Exception Handling

## OOP Concepts Demonstrated

- Encapsulation
- Inheritance
- Polymorphism
- Abstraction
- Composition

## Project Structure

```text
src/
├── model/
│   ├── Account.java
│   ├── Customer.java
│   └── Transaction.java
├── service/
│   └── BankService.java
├── util/
│   └── Validation.java
└── Main.java
```

## Getting Started

### Prerequisites

- Java 17+ (or your project version)
- IDE such as IntelliJ IDEA or Eclipse

### Clone the Repository

```bash
git clone https://github.com/egehank1/Bank_Application.git
cd Bank_Application
```

### Run the Application

Compile and run:

```bash
javac Main.java
java Main
```

Or simply run the project through your IDE.

## Example Workflow

```text
1. Create Account
2. Deposit Money
3. Withdraw Money
4. Transfer Funds
5. View Account Details
6. Exit
```

## Learning Outcomes

This project helped strengthen my understanding of:

- Java fundamentals
- Object-oriented design
- Separation of concerns
- Business logic implementation
- Exception handling
- Software architecture basics

## Future Improvements

- [ ] Transaction history
- [ ] Persistent database storage
- [ ] User authentication
- [ ] GUI implementation
- [ ] REST API version
- [ ] Unit testing
- [ ] Interest calculations

## Author

**Egehan Kılıç**

- GitHub: https://github.com/egehank1
- Portfolio: https://egehankilic.com

## License

This project is intended for educational purposes.
