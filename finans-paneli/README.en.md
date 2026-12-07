# Finance & Reporting Panel

<p><a href="README.md"><img src="https://img.shields.io/badge/TR-T%C3%BCrk%C3%A7e-d9dcd6?style=for-the-badge&labelColor=8a9097" alt="Türkçe"></a> <img src="https://img.shields.io/badge/EN-English-0b7a52?style=for-the-badge" alt="English"></p>

**Finance & Reporting Panel** · 2025 – present · in daily use · built end to end on my own

An in-house web panel that reconciles four branches' daily cash, tracks income, expenses and payroll, and produces the weekly financial position report automatically. [Live demo](https://tunasonmez.com/demo.html) with sample data (37 screens, in Turkish).

**Problem.** Each branch entered its cash into a separate Excel file. Differences were calculated by hand and often noticed days later. Expenses, payroll, loans and card debt lived in different sheets, and the weekly status report was rebuilt by hand every week.

**What I built**
1. **ETL:** Branch Excel files are imported daily; sales and stock data come from the Mikro ERP API; rules block duplicate records; FX rates are pulled from the Central Bank of Turkey.
2. **Daily cash reconciliation:** Expected cash (income − cash outflows) vs. counted cash; every difference is recorded with its explanation.
3. **Income, expenses, payroll:** Category tree, splitting costs across branches, automatic allocation of salaries to the branches staff work in.
4. **Financing:** Loans and instalments, card limits and statements, promissory notes, fixed assets.
5. **Reports:** Weekly financial position (total assets, total liabilities, debt-to-assets ratio, revenue, receipts, average basket, branch breakdown), branch comparison, monthly report.

**Stack:** ASP.NET Core 8 (MVC) · Entity Framework Core · MySQL / MariaDB · Hangfire · EPPlus / ClosedXML · Mikro ERP API · GitHub Actions CI/CD · access restricted to authorised devices.

> Source code is not shared (in-house system). Screenshots use sample data.
