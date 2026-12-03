# Loan EMI Calculator

A small, responsive React component that estimates a loan's monthly EMI, total interest and total repayment.

## Run locally

1. Install [Node.js](https://nodejs.org/) (18 or newer recommended).
2. In this project folder, run:

   ```bash
   npm install
   npm run dev
   ```

3. Open the local URL printed by Vite (usually `http://localhost:5173`).

To create a production build, run `npm run build`.

## Features

- Inputs for loan amount, annual interest rate and tenure in years.
- Validation for empty, non-numeric, zero/negative and out-of-range values.
- Calculates monthly EMI using the standard reducing-balance formula.
- Displays monthly EMI, total interest and total payment in INR.
- Handles a 0% interest rate and adapts to small screens.
- Uses accessible labels, validation messages and a live results region.

## Calculation

Let `P` be principal, `r` be the monthly interest rate (annual rate / 12 / 100), and `n` be the number of monthly instalments (years × 12).

`EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)`

When the interest rate is 0%, `EMI = P / n`.

`Total interest = (EMI × n) − P`

## Assumptions

- Tenure is entered in years; fractional years are accepted and converted to months.
- The calculator is an estimate and does not include processing fees, insurance, taxes or lender-specific rounding.
