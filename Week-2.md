This week, we will be starting to create a basic application for managing bank accounts. The aim of this week's exercises is to set up some basic classes and operations and practice springifying and wiring the classes created. 

The “application” at this stage is very simple and is command line based. You can kick off your application by loading a Spring context (that wires your beans explicitly) in a test and that will be enough. 

The application consists of a `BankService` that will manage bank accounts. For now, this will not manage transactions or be connected to a database, but it does lay the foundations for a service tier that we can connect to via a command line Spring application, a Spring MVC webapp, SOAP and Webservices in subsequent weeks. 

In subsequent weeks, we will use these classes as the basis for applications that we will add logging to (via aspects), persist to a database and use to manage atomic transactions.

## Simple Entity Relationship or Class Diagram
![Simple Entity Relationship or Class Diagram](https://github.com/ramain75/BankOfSpring/blob/wiki-images/SpringTraining.png)

## Actions

Please try to do the following over the coming week:

 1. Read chapter 2 of Spring in Action (Third Edition).
 1. Branch from the template application from the [week2-initial](../tree/week2-initial) branch and follow steps 3-6, below; or branch from [week2-ram-src](../tree/week2-ram-src) and go straight to step 7, depending on whether you want to implement your own source classes or just to springify your application and test it.
 1. In the classes you write, don't use Spring annotations for now. We will add these in a later week.
 1. Add Bank of Spring entity classes as per the diagram above (`User`, `Customer`, `Account`, `AccountTransaction`).
 1. Create a `BankService` interface containing:
    1. `boolean debit(User loggedInUser, Account fromAccount, Account toAccount, long amount)`
    1. `boolean debit(User loggedInUser, Account fromAccount, long amount)`
    1. `boolean credit(User loggedInUser, Account toAccount, Account fromAccount, long amount)` 
    1. `boolean credit(User loggedInUser, Account toAccount, long amount)` 
 1. Implement `BankService`.
    1. `boolean debit(User loggedInUser, Account fromAccount, Account toAccount, long amount)` should:
       1. Check the `User` is valid (for the purposes of this week, just check not null). If not valid, throw a `RuntimeException`.
       1. Check the number of pence given is positive. If not, throw a `RuntimeException`.
       1. Check the balance on the `fromAccount`. If not sufficient for the debit, return `false`. For the purposes of this exercise, 0 is the minimum balance allowed.
       1. Create an `AccountTransaction` object representing the transaction and add it to the `fromAccount`. The `toAccount` for the purpose of the debit is just where the money is going. If it is being withdrawn (i.e. cash), this would be null. 
       1. The act of adding the `AccountTransaction` to the `fromAccount` should update the account balance.
       1. Return `true`.
       1. **Note that the `toAccount` is provided to this method only so that it is able to create the `AccountTransaction` object for the debit and we then don't have to update the interface. Do not credit the `toAccount`. We will do this as part of a compound operation in a future week.**
    1. `boolean debit(User loggedInUser, Account fromAccount, long amount)` should call the above form passing null for the `toAccount` (to be used for cash withdrawls).
    1. `boolean credit(User loggedInUser, Account toAccount, Account fromAccount, long amount)` should:
       1. Check the `User` is valid (for the purposes of this week, just check not null). If not valid, throw a `RuntimeException`.
       1. Check the number of pence given is positive. If not, throw a `RuntimeException`.
       1. Check that the credit will not cause the balance to go above the maximum balance allowed for the `toAccount`. If it would, return `false`.
       1. Create an `AccountTransaction` object representing the transaction and add it to the `toAccount`. The `fromAccount` for the purpose of the credit is just where the money is coming from. If it is being deposited (i.e. cash), this would be null. 
       1. The act of adding the `AccountTransaction` to the `Account` should update the balance.
       1. Return `true`.
       1. **Note that the `fromAccount` is provided to this method only so that it is able to create the `AccountTransaction` object for the credit and we then don't have to update the interface. Do not debit the `fromAccount`. We will do this as part of a compound operation in a future week.**
    1. `boolean credit(User loggedInUser, Account toAccount, long amount)` should call the above form passing null for the `fromAccount` (to be used for counter credits).
 1. In your Spring Context file, explicitly, wire an instance of `User` (or you can just use a `Customer`) in your Spring Context file as the user of the application. We will change this when we do security in a later week.
 1. Wire at least one `Customer` and give that customer some `Account` instances.
 1. Wire a `BankService`.
 1. Write Junit tests to prove your `BankService` works with your Spring Context file.
 1. Create a merge request into the [week2](../tree/week2) branch.

