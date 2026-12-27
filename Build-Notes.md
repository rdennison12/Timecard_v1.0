# API Tutorial

This will be a Timecard application to estimate net pay.



## Commits
* Initial commit
* Added the React+ Vite client
* Add brainstorming for consideration of building the project

### Proposed folder structure

Timecard_v1.0/\
├── pyproject.toml\
├── uv.lock\
├── README.md\
├── Build-Notes.md\
├── .env.example\
├── .gitignore\
├── src/\
│   └── timecard_v1_0/\
│       ├── __init__.py\
│       ├── main.py\
│       ├── config.py\
│       ├── api/\
│       │   ├── __init__.py\
│       │   └── routes/\
│       │       ├── __init__.py\
│       │       ├── pay_estimates.py\
│       │       └── tax_profiles.py\
│       ├── models/\
│       │   ├── __init__.py\
│       │   ├── pay_estimate.py\
│       │   └── tax_profile.py\
│       ├── services/\
│       │   ├── __init__.py\
│       │   └── pay_estimator.py\
│       ├── payroll/\
│       │   ├── __init__.py\
│       │   ├── regular_pay.py\
│       │   ├── overtime.py\
│       │   ├── deductions.py\
│       │   └── taxes/\
│       │       ├── __init__.py\
│       │       ├── federal.py\
│       │       ├── state.py\
│       │       └── local.py\
│       └── data/\
│           ├── __init__.py\
│           └── tax_profiles/\
├── tests/\
│   ├── __init__.py\
│   ├── conftest.py\
│   ├── test_api/\
│   │   └── test_pay_estimates.py\
│   └── test_payroll/\
│       ├── test_overtime.py\
│       └── test_taxes.py\
└── client/\
├── package.json\
├── index.html\
├── vite.config.js\
└── src/\
    ├── main.jsx\
    ├── App.jsx\
    ├── components/\
    ├── pages/\
    └── services/\
        └── api.js\




## Brainstorming

What is needed to calculate a weekly payroll?

* Gross pay
* Deductions
* Net pay

* Hours worked
* Hourly rate
* Overtime rate
* Overtime hours
* Tax rate
* Tax amount
* Insurance amount
* Net pay

### Pseudocode for calculating the above information

Since Python is your primary language, **Python is a good choice for learning and writing the tax calculations**. The existing API is Node.js/Express, though, so using Python means either moving the backend API to Python (for example, FastAPI) or running a separate Python service alongside it. For the simplest first version, keep the tax engine in JavaScript with the existing API; if you want to practice Python, use Python for the backend too rather than adding two communicating servers. In either language, keep calculations in a separate, testable module. Represent money as integer cents and round at defined payroll steps; do not rely on floating-point arithmetic for currency.

```text
estimatePay(input, taxProfiles):
  validate hours >= 0, hourlyRate >= 0, and deduction amounts >= 0

  regularHours = input.regularHours
  overtimeHours = input.overtimeHours
  regularPay = roundToCents(regularHours * input.hourlyRate)
  overtimeRate = input.overtimeRate
    or input.hourlyRate * input.overtimeMultiplier
  overtimePay = roundToCents(overtimeHours * overtimeRate)
  grossPay = regularPay + overtimePay

  preTaxDeductions = sum(input.preTaxDeductions)
  postTaxDeductions = sum(input.postTaxDeductions)
  taxableWages = max(0, grossPay - preTaxDeductions)

  federalWithholding = calculateWithholding(
    taxableWages,
    input.payFrequency,
    input.filingStatus,
    input.yearToDateWages,
    taxProfiles.federal
  )
  stateWithholding = calculateWithholding(
    taxableWages,
    input.payFrequency,
    input.filingStatus,
    input.yearToDateWages,
    taxProfiles.state
  )
  localWithholding = calculateLocalWithholding(
    taxableWages,
    input.locality,
    taxProfiles.local
  )
  socialSecurity = calculateSocialSecurity(
    taxableWages,
    input.yearToDateSocialSecurityWages,
    taxProfiles.socialSecurity
  )
  medicare = calculateMedicare(taxableWages, taxProfiles.medicare)

  totalTaxes = sum(
    federalWithholding,
    stateWithholding,
    localWithholding,
    socialSecurity,
    medicare
  )
  totalDeductions = preTaxDeductions + postTaxDeductions
  netPay = grossPay - totalTaxes - totalDeductions

  return {
    regularPay,
    overtimePay,
    grossPay,
    taxableWages,
    taxes: { federalWithholding, stateWithholding, localWithholding,
             socialSecurity, medicare },
    totalDeductions,
    netPay,
    taxYear: input.taxYear,
    isEstimate: true
  }
```

This is a calculation outline, not a complete tax formula. The tax-profile-specific functions must handle current withholding rules, wage limits, pay frequency, and applicable jurisdiction rules. Overtime eligibility and rates should be supplied or determined using the applicable rules; do not assume every worker's overtime is simply hours over 40.


Need a way to get both state and federal payroll tax information.

* State tax rate
* State tax amount
* Federal tax rate
* Federal tax amount
* List all deductions (e.g. Social Security, State and Federal taxes, etc.)

Where to put the calculation logic?

Recommended setup
* TaxEngine: calculates federal, state, and local withholding from structured tax tables.
* TaxProfiles: versioned yearly data for federal, state, and local rules.
* TaxCalculator: public API for gross pay, filing status, exemptions, and jurisdiction.
* PayEstimator: UI-facing service that combines hours, wages, deductions, and taxes.

For federal taxes, use IRS publications or an IRS/TaxData API, but cache and version the downloaded data. IRS tables and withholding methods change annually, so include a profile effective date and fail safely if no matching year is available.

For states and localities, official state revenue agencies are the authoritative sources. Local rules are harder because they vary by city/county and may use resident/nonresident rules. A maintained state API or licensed payroll-tax provider is likely safer than scraping many agencies. Also support a “state/local tax needs review” result when location or tax rules are ambiguous.

For accurate estimates, do not promise exact payroll withholding—employee benefits, YTD wages, pay-period type, filing settings, and local requirements can alter results. Clearly label the product as an estimate and show its tax-year and jurisdiction coverage.

The separate module and data profiles allow annual updates without rewriting the app. A freemium or subscription model could charge for broader jurisdictions, saved profiles, and recurring tax updates, but verify pricing, security, and tax-advice disclosures before relying on monetization.

## API and tax calculation pseudocode

The Express server should fetch and cache tax profiles. It should not calculate taxes directly inside a route.

```text
GET /api/tax-profile
  Parameters:
    year
    state
    locality
    filingStatus

  1. Validate year, state, locality, and filingStatus.
  2. Look for a cached profile in this order:
     - locality profile
     - state profile
     - federal profile
  3. If a cached profile is missing or expired:
     - Fetch the profile from the applicable official agency or tax-data provider.
     - Normalize the source data into the application's profile format.
     - Store the profile with source, year, effectiveDate, expirationDate,
       and validation status.
  4. Return 404 if the jurisdiction or tax year is not supported.
  5. Return 503 if the source cannot be reached.
  6. Return the profile and indicate whether it is cached or freshly retrieved.
```

```text
POST /api/pay-estimate
  1. Receive:
     - regularHours
     - overtimeHours
     - hourlyRate
     - payFrequency
     - year
     - state
     - locality
     - filingStatus
     - preTaxDeductions

  2. Validate all required values.
  3. Load the applicable federal, state, and local tax profiles.
  4. Calculate:
     regularPay = regularHours * hourlyRate
     overtimePay = overtimeHours * hourlyRate * 1.5
     grossPay = regularPay + overtimePay
     taxablePay = grossPay - preTaxDeductions

  5. Calculate federal withholding using the federal profile.
  6. Calculate state withholding using the state profile.
  7. Calculate local withholding using the local profile, if available.
  8. Calculate Social Security and Medicare using the applicable federal rules.
  9. netPay =
       grossPay
       - federalWithholding
       - stateWithholding
       - localWithholding
       - SocialSecurity
       - Medicare
       - preTaxDeductions
       - otherDeductions

  10. Return the amounts, tax-profile effective dates, source names,
      and a disclaimer that the result is an estimate.
```

```text
Tax profile data shape

{
  jurisdiction: "Federal | State | Local",
  jurisdictionName: "United States | Ohio | Columbus",
  taxYear: 2026,
  effectiveDate: "YYYY-MM-DD",
  expirationDate: "YYYY-MM-DD",
  sourceName: "Official agency or provider name",
  sourceUrl: "Official source URL",
  calculationMethod: "Bracket | Table | Percentage | Flat | Unsupported",
  brackets: [],
  standardDeduction: null,
  additionalRules: {}
}
```

```text
Tax engine pseudocode

calculateEstimate(input, profiles):
  if no federal profile for input.year:
    throw UnsupportedTaxYear("Federal")

  if no state profile for input.year and input.state:
    throw UnsupportedJurisdiction(input.state)

  regularPay = calculateRegularPay(...)
  overtimePay = calculateOvertimePay(...)
  grossPay = regularPay + overtimePay
  taxablePay = applyPreTaxDeductions(grossPay, input.preTaxDeductions)

  federalTax = calculateFederalWithholding(
    taxablePay,
    input.payFrequency,
    input.filingStatus,
    profiles.federal
  )

  stateTax = calculateStateWithholding(
    taxablePay,
    input.payFrequency,
    input.filingStatus,
    profiles.state
  )

  localTax = calculateLocalWithholding(
    taxablePay,
    input.locality,
    profiles.local
  )

  return buildEstimateResponse(...)
```

```text
Nightly or annual tax-profile refresh

  1. Load the configured list of supported jurisdictions.
  2. For each jurisdiction:
     - Find the official source and API.
     - Fetch the current tax year.
     - Validate required fields and calculation values.
     - Compare the normalized result with the existing cached profile.
     - Save a new version if it changed.
     - Log the source, fetch time, and validation result.
  3. Never overwrite the last known-good profile if validation fails.
  4. Notify the app owner or store a warning for profiles near expiration.
```

