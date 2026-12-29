# 📊 Risk Data Analytics

![Risk Data Analytics cover](images/cover.jpg)

A Power BI dashboard for Veridian Analytics that looks at revenue and portfolio risk together. The main question behind the project was simple: the company is selling, but how much of that money is late, and which branches carry the most risk?

## 🎯 Project Overview

Revenue alone does not show the full picture. A branch can look strong in sales while a large part of its outstanding balance is already overdue. So I built this dashboard around four questions:

- How much revenue and cash came in?
- How much money is still outstanding?
- How much of the portfolio is late by more than 30 and 90 days?
- Which branches and customers need attention first?

## 📈 Dashboard Preview

![Risk and portfolio overview dashboard](images/dashboard.jpg)

The first page shows the headline numbers: total revenue of 249.95M, cash inflow of 110.48M, average order value of 49.99K and total outstanding of 69.73M. PAR over 30 days is 14.77% and PAR over 90 days is 5.08%.

The monthly charts show revenue staying close to 18M to 20M through most of 2024, with the strongest month in August at 20.5M. Cash inflow moves in a smaller range, mostly between 7.7M and 9.0M. Both lines drop at the end of the period, which is worth checking before reading it as a real fall in business.

## 🏦 Branch and Risk Analysis

![Branch risk analysis dashboard](images/branches.jpg)

The second page compares the 10 branches. BR-1 has the largest outstanding balance at 7.7M, but it is not the riskiest branch. BR-5 has the highest PAR over 30 days at 18.73%, the highest PAR over 90 days at 6.97%, and the most default customers with 22.

That difference is the main point of the project. The branch with the biggest balance is not always the branch that needs action first.

Out of the 69.73M outstanding, 49.22M (70.58%) sits in the low risk group, 16.98M (24.35%) in medium risk and 3.54M (5.08%) in high risk. There are 156 default customers in total.

## 🔍 Key Insights

- BR-5 needs attention first. It leads in late payments and default customers, even though its outstanding balance is not the largest.
- BR-9 is close behind, with PAR over 30 days at 18.42%.
- BR-8 has the fewest default customers, with 9, and one of the lowest late payment rates.
- Most of the outstanding balance is still low risk, so early follow-up on the medium risk group can stop it from moving into high risk.
- Cash inflow is much lower than revenue, so collection speed matters as much as sales volume in this portfolio.

## 🛠️ Tools Used

- Power BI
- DAX
- Power Query
- Data cleaning and validation

## 📌 What I Would Do Next

- Start collection follow-up with BR-5 and BR-9 customers who are already over 90 days late.
- Watch the medium risk group every month, before those balances become high risk.
- Compare branch targets with risk, not only with revenue, so growth does not hide late payments.
