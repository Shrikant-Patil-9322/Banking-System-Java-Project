VJ Bank: Console Banking System in Java

A menu-based banking program that runs in the terminal. It was built to practise object-oriented programming in Java.

Features
Search an account by ID
View account details
Deposit and withdraw money
Transfer money between savings and current accounts
View a mini statement
Repay a loan
Estimate yearly interest for savings and loan accounts
Account Types
Account	Rules
Savings	Minimum balance Rs. 1,000. Interest rate 4%.
Current	Overdraft up to Rs. 3,000.
Loan	Repayment only. No deposit, withdrawal or transfer. Interest rate 4%.

The minimum deposit is Rs. 100.

OOP Concepts Used
Inheritance: all account types extend the account class.
Method overriding: account types change withdraw, accountInformation or showTransactions.
Polymorphism: all accounts are stored in one ArrayList<account>.
Encapsulation: fields such as name, ID and transaction history are private.
Project Files
File	Purpose
Main.java	Menu and user input
account.java	Base account class
SavingsAccount.java	Savings account
CurrentAcc.java	Current account
loanaccount.java	Loan account (class loanacc)
How to Run

You need JDK 8 or later. Run these commands from the folder that has the .java files:

bash
javac -d out *.java
java -cp out bankacc.Main
Sample Accounts
ID	Name	Type	Starting amount
101	Vishu	Savings	Rs. 10,000
102	Rahul	Current	Rs. 20,000
103	Amit	Loan	Rs. 1,00,000
Known Limitations
A transfer below Rs. 100 takes money from the sender, but the receiver does not get it.
Typing text in place of an account ID or amount crashes the program.
Transactions show the account creation date, not the date of each transaction.
Interest is only estimated. It is never added to any balance.
Data is lost when the program closes.
New accounts cannot be created from the menu.
Amounts are whole rupees only.
