# Mizaneytek

Mizaneytek is a personal finance app for tracking day-to-day spending and planning ahead across accounts and currencies.

[Open Mizaneytek](https://mizaneytek.jalilhadjhabib.com/) · [Help and support](https://mizaneytek.jalilhadjhabib.com/aide)

## What it does

- Organize accounts, income and expenses across multiple currencies.
- Set budgets, record recurring transactions and explore forecasts.
- Review category breakdowns and changes over time with reports.
- Use the installable web app in English, French or Arabic, with right-to-left layout for Arabic.

## Architecture

The React and Vite frontend calls a Laravel REST API. Laravel handles financial records, account access and scheduled work for recurring transactions and notifications. The frontend uses TanStack Query for server state, i18next for language support and Recharts for reports. A service worker supports installation as a progressive web app.

## My role

I built and maintain Mizaneytek as a full-stack product, covering financial workflows, the API, responsive interfaces, localization and deployment.

This repository documents the product. The application source is proprietary.

> Screenshots come from a local run with fictional demo data (invented user, accounts and amounts).

## Landing
<p align="center"><img src="assets/screens/landing-desktop.webp" width="88%" alt="Landing page on desktop"></p>

## Inside the app
<p align="center"><img src="assets/screens/budgets-desktop.webp" width="88%" alt="Budgets with OK, warning and exceeded states"></p>
<p align="center">
  <img src="assets/screens/dashboard-accounts-desktop.webp" width="49%" alt="Accounts grouped by currency with monthly income and expenses"> <img src="assets/screens/reports-desktop.webp" width="49%" alt="Report with key metrics and trends">
</p>
<p align="center">
  <img src="assets/screens/dashboard-mobile.webp" width="30%" alt="Dashboard on mobile">
  <img src="assets/screens/transactions-mobile.webp" width="30%" alt="Accounts and transactions on mobile">
  <img src="assets/screens/budgets-mobile.webp" width="30%" alt="Budgets on mobile">
</p>
<p align="center">
  <img src="assets/screens/forecast-mobile.webp" width="30%" alt="Forecast on mobile">
  <img src="assets/screens/dashboard-ar-mobile.webp" width="30%" alt="Arabic interface, right-to-left">
  <img src="assets/screens/dashboard-light-mobile.webp" width="30%" alt="Light theme on mobile">
</p>
<sub>Multi-currency dashboard, budgets, forecasts, Arabic (RTL) and light/dark themes.</sub>
