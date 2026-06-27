# 💸 Gpay Split Backend - With Extra features

<div align="center">

# 🚀 **From Simple CRUD APIs ➜ Financial System Engineering**

### *"Because backend development isn't just about building APIs... it's about building trust."*

<img src="https://img.shields.io/badge/Python-3.14-blue?style=for-the-badge&logo=python"/>
<img src="https://img.shields.io/badge/Django-6.0-success?style=for-the-badge&logo=django"/>
<img src="https://img.shields.io/badge/MySQL-Database-orange?style=for-the-badge&logo=mysql"/>
<img src="https://img.shields.io/badge/Backend-Engineering-red?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge"/>

---

⭐ **If you like this project, consider giving it a Star!**

</div>

---

# 🌍 The Story

Imagine you're on a weekend trip with your friends.

🏨 Alice pays for the hotel.

⛽ Bob pays for fuel.

🍕 Charlie pays for dinner.

🍿 David books movie tickets.

☕ Emma pays for coffee.

Everything feels fine...

Until the trip ends.

Suddenly everyone starts asking...

> **"Wait... who owes whom?"**

People begin opening calculators.

Messages start flooding the group.

*"Bro... I already paid for lunch!"*

*"No... you still owe me ₹850."*

*"Didn't I already transfer that?"*

Within minutes...

The expense sheet becomes a nightmare.

---

That's where **SplitWise** comes in.

But while using applications like SplitWise and Google Pay Split, one question kept coming to my mind...

> **"What actually happens behind the scenes?"**

How does the system know

* Who owes whom?
* How much is still pending?
* How are reverse debts cancelled?
* How are wallets kept consistent?
* How do financial systems avoid duplicate debts?

I wanted to understand that.

So instead of simply using the application...

I decided to build its backend from scratch.

---

# 🎯 The Goal

This project wasn't created to demonstrate CRUD operations.

It was built to simulate how a **real financial backend** behaves.

The focus was on

✅ Correct Business Logic

✅ Data Integrity

✅ Transaction Safety

✅ Debt Optimization

✅ Financial Traceability

✅ Concurrency Handling

---

# ⚡ What Makes This Different?

Instead of storing expenses...

The system continuously **thinks**.

It automatically

🧠 Calculates debts

⚖️ Optimizes reverse balances

💰 Updates wallets

📜 Maintains audit logs

🏦 Generates account statements

🔄 Simplifies payments

Every operation changes multiple tables while ensuring the database remains completely consistent.

---

# ✨ Features

## 👤 User Management

* 👥 Create Users
* 🏦 Unique Account Number
* 💳 Automatic Wallet Creation
* 💰 Wallet Balance Tracking

---

## 💸 Wallet Management

* Wallet Top-up
* Debit Operations
* Credit Operations
* Balance Validation
* Atomic Updates

---

## 🍕 Expense Splitting

Supports

✅ Equal Split

✅ Custom Split

Example

```text
Restaurant Bill = ₹6000

Paid By Alice

Members

Alice
Bob
Charlie

Each Pays

₹2000
```

---

# 🧠 Intelligent Net Balance Engine

Instead of creating duplicate debts

```
Alice owes Bob ₹2000

Bob owes Alice ₹1500
```

The backend automatically converts it into

```
Alice owes Bob ₹500
```

Less payments.

Less confusion.

Smarter backend.

---

# ⚖️ Settlement Management

Every expense creates settlements.

Each settlement maintains

🟡 Pending

🟢 Paid

The remaining balance continuously changes as debts get adjusted.

---

# 📜 Settlement Ledger

Nothing is deleted.

Nothing is overwritten.

Every financial event becomes part of an immutable audit trail.

Examples

```
SPLIT_CREATED

PAYMENT

NET_OFFSET

PARTIAL_OFFSET

AUTO_SETTLEMENT
```

Perfect for financial tracking.

---

# 🏦 Account Statement System

Inspired by banking applications.

Every wallet movement creates an account statement.

Each entry stores

✔ Opening Balance

✔ Credit / Debit

✔ Transaction Amount

✔ Closing Balance

✔ Description

✔ Timestamp

Example

```
Opening Balance

₹5000

↓

Debit

₹1000

↓

Closing Balance

₹4000
```

The next transaction automatically starts with

```
Opening Balance

₹4000
```

Exactly like a real bank account.

---

# 📊 Transaction History

Complete transaction tracking.

Includes

💰 Wallet Top-up

💳 Split Payment

🔄 Transfers

📥 Credits

📤 Debits

📜 Expense Creation

---

# 💵 Bulk Split Payment

Pay multiple pending settlements in one API.

```
POST

/pay_multiple_splits/
```

---

# 🔒 Financial Consistency

Every wallet update happens inside

```
transaction.atomic()
```

Meaning

Either

✅ Everything succeeds

or

❌ Nothing changes.

No partial updates.

No inconsistent balances.

---

# 🚦 Concurrency Safe

Uses

```
select_for_update()
```

to prevent

❌ Double Payments

❌ Race Conditions

❌ Duplicate Balance Updates

Multiple users can never modify the same wallet simultaneously.

---

# 🗂️ Database Design

```
User

↓

Wallet

↓

Transactions

↓

Split

↓

Split Members

↓

Settlement

↓

Settlement Ledger

↓

Net Balance

↓

Account Statement
```

Each table has one clear responsibility.

---

# 🏗️ Project Workflow

```
👤 User Created

↓

💰 Wallet Created

↓

🍕 Expense Created

↓

👥 Split Members Added

↓

📜 Settlements Generated

↓

⚖️ Net Balance Updated

↓

📒 Ledger Recorded

↓

💳 User Pays

↓

🏦 Wallet Updated

↓

📊 Account Statement Generated

↓

📜 Transaction Recorded

↓

✅ Settlement Closed

↓

🎉 Split Completed
```

---

# 💡 Engineering Concepts Used

🐍 Python

🌿 Django

🛢️ MySQL

📦 Django ORM

🔄 Transactions

🔒 Row-Level Locking

⚖️ Debt Netting Algorithm

🏦 Financial Ledger Pattern

📜 Account Statement Design

🧠 Business Logic Engineering

⚡ Query Optimization

🔗 Foreign Keys

🛡️ Error Handling

---

# 🔥 Biggest Challenges

This project wasn't built in one attempt.

It evolved through countless debugging sessions.

Some of the problems solved included:

✅ Reverse debt cancellation

✅ Wallet inconsistency

✅ Settlement synchronization

✅ Bulk payment handling

✅ Transaction history generation

✅ Account statement generation

✅ Race condition prevention

✅ Financial audit trail

Many APIs returned **200 OK**...

Yet the business logic was still wrong.

Those debugging sessions taught me one important lesson:

> **"Correct APIs don't always mean correct systems."**

---

# 📚 What I Learned

This project completely changed my understanding of backend development.

I learned that backend engineering is not about writing APIs.

It's about designing systems that can safely manage money, preserve data integrity, and handle real-world business rules.

Through this project, I strengthened my understanding of

* Financial System Design
* Database Modeling
* Business Logic Design
* Transaction Management
* Atomic Operations
* Concurrency Control
* System Thinking
* Debugging Complex Workflows

---

# 🚀 Future Improvements

* 🔐 Authentication & Authorization
* 👥 Group Expense Management
* 🔔 Notifications
* 📈 Analytics Dashboard
* 🌍 Multi-Currency Support
* 🐳 Docker Deployment
* ⚡ Redis Caching
* ☁️ AWS Deployment
* ⚛️ React Frontend
* 📱 Mobile-Friendly UI

---

# 🛠️ Tech Stack

| Technology    | Usage                |
| ------------- | -------------------- |
| 🐍 Python     | Programming Language |
| 🌿 Django     | Backend Framework    |
| 🛢️ MySQL     | Database             |
| 📦 Django ORM | Database Operations  |
| 📬 Postman    | API Testing          |
| 🔧 Git        | Version Control      |
| 🐙 GitHub     | Repository Hosting   |

---

<div align="center">

# 👨‍💻 About Me

## **Deepak Harish T M**

🚀 Python Backend Developer

📧 **[harishdeepak35@gmail.com](mailto:harishdeepak35@gmail.com)**

📱 **+91 8778658798**

🌐 **Portfolio**
https://deepakharish-murali-portfolio.vercel.app

💻 **GitHub**
https://github.com/deepakharish17

---

### ⭐ "Every bug solved is another lesson learned."

### ⭐ "Every project built is another step toward becoming a better engineer."

---

**If you enjoyed exploring this project, don't forget to ⭐ the repository!**

</div>
