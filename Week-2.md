This week, we will be starting to create a basic application for managing bank accounts. The aim of this week's exercises is to set up some basic classes and operations and practice springifying and wiring the classes created.

A `BankService` will manage bank accounts. For now, this will not manage transactions or be connected to a database, but it does lay the foundations for a service tier that we can connect to via a command line Spring application, a Spring MVC webapp, SOAP and Webservices in subsequent weeks. 

In subsequent weeks, we will use these classes as the basis for applications that we will add logging to (via aspects), persist to a database and use to manage atomic transactions.

Please try to do the following over the coming week:

 1. Read chapter 2 of Spring in Action (Third Edition).
 1. Branch from the template application from the [week2-initial](../tree/week2-initial) branch.
 1. Add Bank of Spring entity classes as per the diagram below (`User`, `Customer`, `Account`, `AccountTransaction`).
 1. For now, wire a `User` as the user of the application. We will change this when we do security in a later week.
 1. Wire a `Customer` and inject an `Account`.
 1. Create a `BankService` interface containing:
    1. `boolean debit(User loggedInUser, Account fromAccount, Account toAccount, long)`
    1. `boolean credit(User loggedInUser, Account toAccount, Account fromAccount, long)` 
 1. Implement `BankService`.
    1. `boolean debit(User loggedInUser, Account fromAccount, Account toAccount, long)` should:
       1. Check the `User` is valid (for the purposes of this week, just check not null). If not valid, throw a `RuntimeException`.
       1. Check the number of pence given is positive. If not, throw a `RuntimeException`.
       1. Check the balance on the `fromAccount`. If not sufficient for the debit, return `false`. For the purposes of this exercise, 0 is the minimum balance allowed.
       1. Create an `AccountTransaction` object representing the transaction and add it to the `fromAccount`. The `toAccount` for the purpose of the debit is just where the money is going. If it is being withdrawn (i.e. cash), this would be null. 
       1. The act of adding the `AccountTransaction` to the `fromAccount` should update the account balance.
       1. Return `true`.
    1. `boolean credit(User loggedInUser, Account toAccount, Account fromAccount, long)` should:
       1. Check the `User` is valid (for the purposes of this week, just check not null). If not valid, throw a `RuntimeException`.
       1. Check the number of pence given is positive. If not, throw a `RuntimeException`.
       1. Check that the credit will not cause the balance to go above the maximum balance allowed for the `toAccount`. If it would, return `false`.
       1. Create an `AccountTransaction` object representing the transaction and add it to the `toAccount`. The `fromAccount` for the purpose of the credit is just where the money is coming from. If it is being deposited (i.e. cash), this would be null. 
       1. The act of adding the `AccountTransaction` to the `Account` should update the balance.
       1. Return `true`.
 1. Test `BankService`.
 1. Create a merge request into the [week2](../tree/week2) branch.

TODO: Add ERD/Class Diagram.