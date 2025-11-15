# Finance-Manager
The Personal Finance Manager is a simple Java application that helps users record and track their daily financial activities. Many people struggle to remember how much they spend or earn every day. This project solves that problem by allowing users to add income and expenses and view their financial summary at any time.

The application works through the command line and follows a menu-driven approach. Users can choose different options such as adding a transaction, viewing all transactions, or checking their summary.

The project is developed using Object-Oriented Programming (OOP). It uses three important classes:

1. Transaction Class

This class represents a single financial activity.
It stores:

Date

Description

Amount

Type (Income/Expense)

Category

Whenever the user adds a new transaction, an object of this class is created.

2. FinanceManager Class

This class manages all the transactions.
Its responsibilities include:

Adding a transaction to the list

Displaying all transactions in a formatted way

Calculating total income, total expenses, and balance

Saving transactions to a file

Loading transactions when the program starts

This class uses file handling to store data permanently in transactions.txt.

3. PersonalFinanceManager (Main Class)

This is the class that interacts with the user.
It displays the menu and reads user inputs using the Scanner class.
Based on user choice, it calls methods of the FinanceManager class.

 Working Principle

The program starts and loads previous transactions from the file.

It displays a menu with four options.

The user enters a choice.

If the user adds a transaction, the system creates a Transaction object and stores it.

The data gets saved to the file so it is not lost.

The user can view all their transactions anytime.

The summary option calculates total income, expenses, and balance.

 Advantages of the Project

Helps in personal budgeting

Simple and easy to use

Data is permanently stored

Shows clear financial summary

Uses important Java concepts

 Applications

This type of system can be used in:

Personal finance tracking

Student budget management

Small shop/household expense tracking

Digital diary of daily spending
