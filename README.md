# Bank Application

A JavaFX desktop application for bank accounts and transfers, with JSON storage, five custom
exceptions and 33 JUnit tests.

I built it to practice software design and object-oriented programming in a realistic
banking scenario.

## What it does

- Create, open and delete accounts
- Add and delete payments and transfers, with the current balance on screen
- Sort transactions, or show only incoming or only outgoing ones
- Store every account as a JSON file, with a custom Gson serializer and deserializer
- Report mistakes, such as an account that already exists, in a dialog

## How it is built

- `Transaction` is the base class. `Payment` and `Transfer` extend it, and `IncomingTransfer`
  and `OutgoingTransfer` extend `Transfer`.
- `PrivateBank` implements the `Bank` interface and handles accounts, balances and files.
- Two JavaFX views, `main-view.fxml` and `account-view.fxml`, have a controller each.
- The tests cover payments, transfers and both bank classes.

## Run it

You need Java 17 and Maven.

```bash
git clone https://github.com/egehankilic/Bank_Application.git
cd Bank_Application
mvn javafx:run   # start the application
mvn test         # run the tests
```

## Author

Egehan Kılıç · [Website](https://www.egehankilic.com) · [GitHub](https://github.com/egehankilic)

This project is intended for educational purposes.
