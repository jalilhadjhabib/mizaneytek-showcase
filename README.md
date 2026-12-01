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
<p align="center"><img src="assets/screens/miz-landing-desktop.webp" width="88%" alt="Landing page on desktop"></p>

## Inside the app
<p align="center"><img src="assets/screens/miz-dashboard-desktop.webp" width="88%" alt="Dashboard with totals by currency and accounts"></p>
<p align="center"><img src="assets/screens/miz-budgets-desktop.webp" width="88%" alt="Budgets with progress, used and remaining amounts"></p>
<p align="center"><img src="assets/screens/miz-reports-desktop.webp" width="88%" alt="Report with key metrics and trends"></p>
<p align="center">
  <img src="assets/screens/miz-dashboard-mobile.webp" width="30%" alt="Dashboard on mobile">
  <img src="assets/screens/miz-transactions-mobile.webp" width="30%" alt="Accounts and transactions on mobile">
  <img src="assets/screens/miz-budgets-mobile.webp" width="30%" alt="Budgets on mobile">
</p>
<p align="center">
  <img src="assets/screens/miz-forecast-mobile.webp" width="30%" alt="Forecast on mobile">
  <img src="assets/screens/miz-dashboard-ar-mobile.webp" width="30%" alt="Arabic interface, right-to-left">
  <img src="assets/screens/miz-dashboard-light-mobile.webp" width="30%" alt="Light theme on mobile">
</p>
<sub>Multi-currency dashboard, budgets, forecasts, Arabic (RTL) and light/dark themes.</sub>
