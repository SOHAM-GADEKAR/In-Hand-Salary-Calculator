# 💰 In-Hand Salary Calculator

**Contributor:** SOHAM-GADEKAR  
**Domain:** Frontend  
**Difficulty:** Intermediate  
**Tech Stack:** HTML5, CSS3, JavaScript (ES6+), Chart.js

---

## 📝 Description

A comprehensive **In-Hand Salary Calculator** that helps employees understand their actual take-home salary after all deductions.
The app calculates PF contributions, Professional Tax, and Income Tax (TDS) based on the latest FY 2025-26 tax slabs.
It provides a detailed breakdown with visual charts to make salary components crystal clear!

Perfect for fresh graduates receiving offer letters, employees planning their finances, and anyone wanting to understand their salary structure better.

---

## 🎯 Features

* 💵 Accurate salary breakup calculation based on offer letter components
* 📊 Support for both **New** and **Old Tax Regime** (FY 2025-26)
* 🔢 Real-time calculation of:
  - Monthly & Annual Gross Salary
  - Employee PF (12% of Basic)
  - Professional Tax (State-dependent)
  - Monthly TDS with detailed tax slab breakdown
  - Net In-Hand Salary (Monthly & Annual)
* 📈 Interactive **Pie Chart** visualization using Chart.js
* 🧮 Detailed tax calculation breakdown showing income taxed at each slab
* 💡 Helpful tooltips explaining each salary component
* 🔄 Auto-recalculation on input change
* 📱 Fully responsive design for mobile, tablet, and desktop
* 🎨 Modern gradient UI with smooth animations

---

## 🛠️ Tech Stack

* **HTML5** - Semantic structure with form validation
* **CSS3** - Modern gradient design with flexbox/grid layout
* **JavaScript (ES6+)** - Calculation logic and DOM manipulation
* **Chart.js** - Interactive salary distribution visualization

---

## 🚀 How to Run

### Method 1: Direct Browser

1. Download or clone the repository
2. Ensure all three files (`index.html`, `style.css`, `script.js`) are in the same folder
3. Open `index.html` in your browser
4. Enter your salary components and click "Calculate In-Hand Salary"!

### Method 2: Live Server (Recommended)

1. Install VS Code and Live Server extension
2. Right-click `index.html` → **Open with Live Server**
3. The app will open at `http://localhost:5500`

### Method 3: GitHub Pages

1. Fork/Upload the repository to GitHub
2. Go to repository Settings → Pages
3. Select the main branch and save
4. Access your calculator at `https://yourusername.github.io/salary-calculator/`

---

## 📁 Project Structure

```
salary-calculator/
├── index.html          # Main HTML structure
├── style.css           # Styling and responsive layout
├── script.js           # Calculation logic and Chart.js integration
└── README.md           # Project documentation
```

---

## 💻 Code Highlights

### Tax Calculation Engine (New Regime FY 2025-26)

```javascript
const slabs = [
    { limit: 300000, rate: 0, name: '0 - 3L' },
    { limit: 600000, rate: 5, name: '3L - 6L' },
    { limit: 900000, rate: 10, name: '6L - 9L' },
    { limit: 1200000, rate: 15, name: '9L - 12L' },
    { limit: 1500000, rate: 20, name: '12L - 15L' },
    { limit: Infinity, rate: 30, name: '15L+' }
];
```

### Monthly Gross Calculation

```javascript
const monthlyGross = basicSalary + allowances + bonus + additionalBonus;
const annualGross = monthlyGross * 12;
```

### Taxable Income Computation

```javascript
const standardDeduction = 75000; // FY 2025-26
const employeePFAnnual = (basicSalary * employeePFPercent / 100) * 12;
const taxableIncome = annualGross - standardDeduction - employeePFAnnual;
```

### In-Hand Salary Formula

```javascript
const totalMonthlyDeductions = employeePFMonthly + professionalTax + monthlyTDS;
const monthlyInHand = monthlyGross - totalMonthlyDeductions;
```

### Dynamic Chart Visualization

```javascript
salaryChart = new Chart(ctx, {
    type: 'pie',
    data: {
        labels: ['In-Hand', 'Employee PF', 'Professional Tax', 'TDS'],
        datasets: [{
            data: [monthlyInHand, employeePFMonthly, professionalTax, monthlyTDS],
            backgroundColor: ['#38ef7d', '#667eea', '#764ba2', '#e74c3c']
        }]
    }
});
```

---

## 📚 Learning Outcomes

### Skills Practiced

* ✅ Form handling and validation
* ✅ Complex financial calculations
* ✅ DOM manipulation and dynamic updates
* ✅ Chart.js integration for data visualization
* ✅ Responsive CSS Grid and Flexbox layouts
* ✅ JavaScript event listeners and state management
* ✅ Number formatting for Indian currency (₹)

### Concepts Learned

* Understanding Indian tax slabs and calculations
* Implementing multi-step calculation logic
* Creating reusable calculation functions
* Building professional financial tools
* Handling edge cases in tax calculations
* Responsive design principles

---

## 🎨 Customization Ideas

1. **Save Multiple Scenarios** - Compare different salary offers
2. **HRA Exemption Calculator** - Add detailed HRA tax exemption logic
3. **Investment Suggestions** - Recommend tax-saving investments
4. **PDF Export** - Generate downloadable salary breakdown report
5. **Comparison Mode** - Compare Old vs New tax regime side-by-side
6. **Bonus Calculator** - Annual bonus impact on take-home
7. **EMI Affordability** - Show how much EMI you can afford
8. **Dark Mode Toggle** - Add theme switching
9. **Multi-language Support** - Hindi, Tamil, etc.
10. **Salary Growth Projections** - Show 3-5 year salary growth

---

## 🧮 Tax Regime Information

### New Tax Regime (FY 2025-26)
| Income Slab | Tax Rate |
|-------------|----------|
| ₹0 - ₹3L    | 0%       |
| ₹3L - ₹6L   | 5%       |
| ₹6L - ₹9L   | 10%      |
| ₹9L - ₹12L  | 15%      |
| ₹12L - ₹15L | 20%      |
| Above ₹15L  | 30%      |

**Note:** 4% Health & Education Cess applies on total tax

### Key Deductions
- Standard Deduction: ₹75,000
- Employee PF: Fully deductible from taxable income
- Professional Tax: State-dependent (₹200/month typical)

---

## 🐛 Known Issues

* None currently
* If you encounter any calculation discrepancies, please report them

---

## 🚀 Future Enhancements

* [ ] Add 80C deductions (LIC, PPF, ELSS)
* [ ] HRA exemption calculator
* [ ] Section 80D (Health Insurance) support
* [ ] Home loan interest deduction (24b)
* [ ] Salary comparison tool
* [ ] Historical data tracking
* [ ] State-wise Professional Tax rates
* [ ] Export to PDF/Excel
* [ ] Share results via link
* [ ] Mobile app version

---

## 📱 Screenshots

### Desktop View
*Clean, professional interface with gradient design*

### Mobile View
*Fully responsive layout for on-the-go calculations*

### Results Section
*Detailed breakdown with visual chart representation*

---

## 📄 License

MIT License — Free to use, modify, and share!

---

## 🤝 Contributing

This project is open for contributions!
Feel free to:

* Fork and improve
* Report calculation bugs
* Add new features
* Submit pull requests
* Suggest enhancements

---

## 🙏 Acknowledgments

* Tax slab information: [Income Tax Department](https://www.incometax.gov.in/)
* Chart visualization: [Chart.js](https://www.chartjs.org/)
* Icons and emojis for better UX

---

## 📞 Support

For issues or questions:
- Open an issue on GitHub
- Contact: Soham Gadekar
- Check documentation for calculation formulas

---

**Happy Calculating! 💰📊**

*Know your worth, plan your finances!*