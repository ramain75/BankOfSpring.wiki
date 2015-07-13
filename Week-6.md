The purpose of this week is to understand and practice using JPA and Hibernate as alternatives to basic JDBC access in Spring.

## Actions

 1. Read the rest of chapter 5.
 1. Branch from week6-initial.
 1. Add a Hibernate implementation of `AccountDAO` to BankOfSpring that can be used in place of `AccountDAOJDBCImpl`. You may also need to update `Account`, as well as the xml configuration files.
 1. Add a JPA implementation of `AccountDAO` to BankOfSpring that can be used in place of `AccountDAOJDBCImpl`. You may also need to update `Account`, as well as the xml configuration files.
 1. Add new test classes extending `AbstractAccountDAOTest` to show that the new DAOs function as expected.
 1. Add other DAOs if you have the time and inclination.