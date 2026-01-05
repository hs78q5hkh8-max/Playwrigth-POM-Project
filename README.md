# Playwright POM Project

## SE302 - Software Testing and Maintenance
**International University of Sarajevo**

| | |
|---|---|
| **Student** | Ilayda Gunaydin |
| **Student ID** | 210302196 |
| **Professor** | Amina Seferagic |
| **Lab Instructor** | Ismar Aganovic |
| **Date** | January 2026 |

## Overview
Automated testing suite for SauceDemo e-commerce application using Playwright with Page Object Model (POM) design pattern.

**Application Under Test:** https://www.saucedemo.com

## Project Structure
```
playwright-pom-project/
├── pages/
│   ├── BasePage.js
│   ├── LoginPage.js
│   ├── InventoryPage.js
│   ├── CartPage.js
│   ├── CheckoutPage.js
│   ├── ProductDetailPage.js
│   └── HeaderComponent.js
├── tests/
│   ├── smoke/
│   │   └── smoke.spec.js
│   └── functional/
│       ├── login.spec.js
│       ├── inventory.spec.js
│       ├── cart.spec.js
│       └── checkout.spec.js
├── test-data/
│   └── testData.js
├── playwright.config.js
├── package.json
└── README.md
```

## Installation
```bash
npm install
npx playwright install
```

## Running Tests
```bash
npm test                    # Run all tests
npm run test:smoke          # Run smoke tests only
npm run test:functional     # Run functional tests only
npm run test:headed         # Run with browser visible
npm run report              # View HTML report
```

## Test Cases (15 Total)

### Smoke Tests (5)
| ID | Test Case | Description |
|----|-----------|-------------|
| SM-01 | Homepage Load | Verify homepage loads correctly |
| SM-02 | Valid Login | Verify login with valid credentials |
| SM-03 | Products Display | Verify products displayed after login |
| SM-04 | Add to Cart | Verify item can be added to cart |
| SM-05 | Logout | Verify user can logout |

### Functional Tests (10)
| ID | Test Case | Description |
|----|-----------|-------------|
| FN-01 | Invalid Login | Verify error for wrong password |
| FN-02 | Locked User | Verify error for locked user |
| FN-03 | Empty Fields | Verify error for empty credentials |
| FN-04 | Sort A-Z | Verify alphabetical sorting |
| FN-05 | Sort by Price | Verify price sorting |
| FN-06 | Multiple Items | Verify adding multiple items |
| FN-07 | Remove Item | Verify item removal from cart |
| FN-08 | Checkout | Verify complete checkout process |
| FN-09 | Validation | Verify checkout form validation |
| FN-10 | Product Detail | Verify product detail page |

## Test Credentials
| User Type | Username | Password |
|-----------|----------|----------|
| Standard | standard_user | secret_sauce |
| Locked | locked_out_user | secret_sauce |

## Technologies
- **Playwright** - Test automation framework
- **JavaScript** - Programming language
- **Node.js** - Runtime environment
- **Page Object Model** - Design pattern
