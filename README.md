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

## Screenshots

<img src="assets/showcase/desktop.jpg" alt="Public personal finance overview on desktop" width="720">

<img src="assets/showcase/mobile.jpg" alt="Public personal finance overview at a mobile width" width="250">

## In-app example

The figures in these examples are fictional.

<img src="assets/budgets.png" alt="Example budgets on desktop" width="720">

<img src="assets/mobile.png" alt="Example multi-currency dashboard on mobile" width="250">
