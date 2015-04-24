 1. Branch from the template application from the [week2-initial](../tree/week2-initial) branch.
 1. Add Bank of Spring entity classes as per the diagram below (`User`, `Customer`, `Account`, `Transaction`).
 1. For now, autowire a `User` as the logged in user. We will change this when we do security in a later week.
 1. Autowire a `Customer` and inject an Account.
 1. Create a `BankAccount` interface containing:
    1. `boolean debit(User, Account, long)`
    1. `boolean credit(User, Account, long)` 
 1. Implement `BankAccount`.
    1. `boolean debit(User, Account, long)` should:
       1. Check the `User` is valid (for the purposes of this week, just check not null). If not valid, throw a `RuntimeException`.
       1. Check the number of pence given is positive. If not, throw a `RuntimeException`.
       1. Check the balance on the `Account`. If not sufficient for the debit, return `false`. For the purposes of this exercise, 0 is the minimum balance allowed.
       1. Create a `Transaction` object representing the transaction and add it to `Account`. The act of adding the `Transaction` to the `Account` should update the account balance.
       1. Return `true`.
    1. `boolean credit(User, Account, long)` should:
       1. Check the `user` is valid (for the purposes of this week, just check not null). If not valid, throw a `RuntimeException`.
       1. Check the number of pence given is positive. If not, throw a `RuntimeException`.
       1. Check that the credit will not cause the balance to go above the maximum balance allowed for the `Account`. If it would, return `false`.
       1. Create a `Transaction` object representing the transaction and add it to the `Account`. The act of adding the `Transaction` to the `Account` should update the balance.
       1. Return `true`.
 1. Test `BankAccount`.
 1. Create a merge request into the [week2](../tree/week2) branch.

TODO: Add ERD/Class Diagram.