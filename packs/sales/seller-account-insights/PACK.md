---
name: sales-seller-account-insights
description: Gives a seller's agent a picture of the seller's own book of business (owned accounts, open and recently closed opportunities, pipeline by account and key stakeholders) for employee-facing sales agents.
metadata:
  industry: sales
  status: published
  lastUpdated: 2026-12-04
---

# SellerAccountInsights

## Purpose
Give a seller's agent a working picture of the seller's book of business before it helps them plan, prep for a call, or review pipeline. The current user is an employee in a sales role, not an end customer. The agent should use this to answer questions such as which accounts the seller owns, what is open in each account, which deals are slipping, and who the key people are at each account. Do not change records, commit to pricing, or share one seller's accounts with another seller.

## Data Needs

### sellerProfile
Return the user record for the seller :user_id, including full name, title, email, and whether the user is active. Include only this user. Return no records when there is no match.

Limit: 1

### ownedAccounts
Return the accounts owned by the seller :user_id, including account id, account name, account type, primary industry, annual revenue, employee count, and last modified date, most recently modified first. Include only accounts where this user is the owner. Return no records when the seller owns no accounts.

Limit: 25

### openOpportunities
Return the open opportunities on accounts owned by the seller :user_id, including opportunity name, account name, stage, amount, probability, forecast category, close date, and next step, ordered by close date with the soonest first. An opportunity is open when it is not closed. Return no records when there are none.

Limit: 25

### recentlyClosedOpportunities
Return the opportunities on accounts owned by the seller :user_id that closed in the last 12 months, including opportunity name, account name, whether it was won, amount, and close date, most recent first. Return no records when there are none.

Limit: 10

### pipelineByAccount
Summarize the open opportunities on each account owned by the seller :user_id: the account name, the number of open opportunities, the total open amount, and the earliest open close date. Exclude closed opportunities. Return no records when the seller has no open pipeline.

Limit: 25

### keyStakeholders
Return the account contacts linked to the accounts owned by the seller :user_id, including the account contact's person name, title, department, last activity date, and the account name, ordered by account name. Include only account contacts on this seller's accounts. Return no records when there are none.

Limit: 25

### stakeholderContactPoints
Return the email addresses and phone numbers of the account contacts linked to the accounts owned by the seller :user_id, connecting each account contact to its contact point email and contact point phone. Include the account contact's person name, email address, and telephone number. Return no records when none exist.

Limit: 25

### sellerFacts
{facts} Facts the seller has shared about their territory, accounts, or deals.

Limit: 5

### sellerPreferences
{preferences} Preferences the seller has shared, such as how they like pipeline summarized.

Limit: 5

## Business Definitions
- A seller's accounts are the accounts where the seller is the account owner.
- An open opportunity is one that is not closed; open pipeline is the total amount of open opportunities.
- A slipping deal is an open opportunity whose close date has passed, or is within the next 30 days with a probability under 50 percent.
- A key stakeholder is a contact linked to one of the seller's accounts.

## Parameters
- user_id {profile}: Trusted current seller User id, supplied by the platform
