---
name: check-before-credit
description: Check customers or suppliers in the UK, France or Norway for insolvency notices before goods go out on credit, a deposit is paid or a debt grows older. For requests like "is this customer going bust", "check my debtor list", "anything wrong with these suppliers", "can we ship on account", or when somebody asks what to do about a company in liquidation that owes them money.
---

# Before the goods go out

The person asking usually has a van waiting or an unpaid invoice in front of them. They need three things in this order: who is in trouble, what it means for their money, what has to happen by which day.

## 1. Take the list as it is
From the chat, a spreadsheet, an ageing report, an export of the accounts. You need the company's name as on the invoice, or its registration number, and the country. Take numbers where there are any. Don't ask for anything the list already says. Leave out private people and sole traders, and say that you did.

Call `check_companies` with at most ten at a time, each as `GB: …`, `FR: …` or `NO: …`. More than ten: go on with the next ten until the list is through. If you know where their business sits, pass `creditor_country`, because French claim deadlines depend on it.

## 2. Make sure it's the right company
A company found by name can be a namesake. Compare the town or the number with what the list says. If the tool offers near names, choose only when the address settles it, else ask. A shop's sign is often not the company: look for the legal name in their footer or on the invoice.

## 3. Say it so that it can be acted on
- Start with the ones that matter, worst first: name, what was published and when, the day, the money at stake if the list shows it.
- **A petition is not an insolvency.** It is somebody asking the court. It can be paid or dismissed before the hearing. Never write "bankrupt" for it.
- "Closing down, declared solvent" means that creditors should be paid. They still have to come forward.
- "No insolvency notice found" is never "healthy". Say what was looked at and up to which day.
- Give the notice's own address for each one, so that the person can read it.
- The quiet ones go into one line at the end.

## 4. What usually helps next
Offer the one step that fits, and only that:
- **Petition filed:** hold deliveries on credit until the hearing, or ask for payment before delivery. Remind them that a payment taken after a petition was presented can be challenged if the company is wound up later: ask a solicitor before accepting a large one.
- **In liquidation or administration, and they are owed money:** draft the claim to the person named in the answer: who they are, the sum, the invoices with date and number, what is attached. If goods were sold under retention of title, say so in the first sentence of the letter, with a list of what is still unpaid. If a last day stands in the answer, put it on top.
- **A supplier in trouble:** list what was paid in advance and not delivered yet.

Draft the letter. The person sends it. You are not their lawyer: where a right hangs on a detail, name the detail and tell them to have it checked.
