# Switch2EV

Switch2EV is a simple frontend project that helps users compare petrol vehicle running costs with electric vehicle running costs. It also includes an EMI calculator for EV loan planning.

## Pages

- `index.html` - EV savings calculator
- `emi.html` - EV loan EMI calculator

## Features

### EV Savings Calculator

- Daily usage slider
- Petrol vehicle mileage input
- Petrol cost input
- Electricity cost per unit input
- EV mileage per unit input
- Petrol vehicle price and EV vehicle price comparison
- Monthly petrol cost
- Monthly EV electricity cost
- Monthly savings
- Annual savings
- Payback period calculation
- Month-by-month savings chart
- Reset button
- Input validation messages
- Animated result values
- LocalStorage support
- Mobile responsive UI

### EMI Calculator

- Loan amount input
- Down payment input
- Interest rate input
- Loan term in months
- Live EMI calculation
- Total interest calculation
- Total payment calculation
- Financed amount calculation
- Month-by-month EMI breakup
- Principal and interest visual bars
- Reset button
- Input validation messages
- LocalStorage support
- Mobile responsive UI

## How To Run

Open this file in your browser:

```text
ev saving calculator/index.html
```

Then click the **Calculate EMI** button to open the EMI calculator.

You can also open the EMI calculator directly:

```text
ev saving calculator/emi.html
```

## Tech Used

- HTML
- Tailwind CSS CDN
- JavaScript
- LocalStorage

## Important Note

This project uses Tailwind CSS through CDN:

```html
<script src="https://cdn.tailwindcss.com"></script>
```

So the styling needs internet access. The calculator logic is written in plain JavaScript and does not need any build setup.

## Folder Structure

```text
ev saving calculator/
  index.html
  emi.html
  README.md
```

## Future Improvements

- Add dark mode
- Add CO2 savings calculation
- Add PDF/download result option
- Add vehicle model presets
- Add chart library for better graphs
- Convert the project into a React or Next.js app
