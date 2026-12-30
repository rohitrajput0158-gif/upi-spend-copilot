# AI Financial Copilot

Build a personal finance app that combines transactions from multiple accounts, explains spending, tracks upcoming bills, and estimates how much the user can safely spend.

## MVP

- Let users import transactions from CSV files and simulated bank accounts.
- Show accounts, balances, transactions, spending categories, and summaries in one dashboard.
- Automatically categorise transactions and let users correct categories.
- Detect duplicate transactions, recurring payments, and unusual spending. Explain why an item was flagged.
- Let users set budgets and financial goals.
- Track upcoming bills and show reminders.
- Provide a chat assistant for questions about spending, budgets, bills, and purchase affordability.
- Calculate a daily safe-to-spend estimate using available balance, pending transactions, upcoming bills, essential expenses, emergency reserve, and days until expected income.
- Recalculate the estimate when relevant financial data changes.
- Clearly label estimates and stale data. Do not invent missing information.

## AI workflow

Use an orchestrator to understand each request, choose relevant specialist tasks, combine their results, check calculations, and explain the answer.

Possible specialist tasks:

- Transaction cleanup and consolidation
- Expense categorisation
- Spending analysis and anomaly detection
- Budget calculations
- Bill and subscription reminders

Use deterministic code for financial calculations. Use the AI model for natural-language understanding and explanations. Do not let an AI response replace or override the underlying transaction data.

## Example interactions

- “How much did I spend on food this month?”
- “Which subscriptions are recurring?”
- “Why did my safe-to-spend amount change?”
- “Can I afford headphones for ₹2,500?”

For purchase questions, show the estimated impact on the remaining spendable amount and daily allowance. Never initiate payments.

## Data and security

Store user-specific accounts, transactions, budgets, recurring payments, goals, and reminders. Let users review and correct their records.

For the prototype, use CSV uploads and simulated account data. Never ask for banking passwords, OTPs, or UPI PINs. Clearly distinguish simulated data from real data. Require explicit user approval for any future real financial action.

## Suggested stack

Use the stack that best fits the team’s skills and available time. Suggested options:

- Frontend: React or React Native
- Backend: Python with FastAPI
- Database: PostgreSQL
- Data processing: Pandas
- Agent orchestration: LangGraph
- LLM: Gemini or OpenAI API

## Demo flow

1. Import CSV transactions from three simulated accounts.
2. Consolidate and categorise the transactions.
3. Show spending summaries and flag an unusual change.
4. Detect upcoming rent, bills, and subscriptions.
5. Calculate the daily safe-to-spend estimate and explain it.
6. Ask whether a ₹2,500 purchase is affordable and show its estimated impact.

Build a working, polished MVP first. Keep the financial calculations transparent and explainable.
