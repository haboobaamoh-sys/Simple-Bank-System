# Simple Bank System

I built this simple banking system in **Java** 
The project manages customers, accounts, and financial transactions while handling specific banking rules.

## What it does:
- **Customers**: Can have one or more accounts.
- **Core Operations**: Supports Deposit, Withdraw, Transfer, and Print Statement.
- **History Log**: Every transaction tracks the amount, type, date, and final balance.

## Account Types & Rules:
1. **Savings Account**: 
   - Has a minimum balance of **500 EGP**. 
   - Rejects any withdrawal that drops the balance below 500.
2. **Current Account**: 
   - Has an overdraft limit of **-1000 EGP**. 
   - Allows the balance to go negative up to that limit.

## Code Structure:
- `BankAccount` is an abstract class used as a base.
- `SavingsAccount` and `CurrentAccount` inherit from it and override the `withdraw()` method.
- All classes are inside `Main.java` to make it super easy to run.

## Quick Test:
Just run the `Main` class. It simulates a customer depositing, withdrawing, and failing a transfer due to insufficient funds, then prints out the transaction history statement.
