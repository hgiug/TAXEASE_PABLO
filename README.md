# Business Hub

Update the EXISTING TaxEase application. Do not rebuild the website from scratch. Keep the current UI, design system, navigation, components, and overall visual style.

Implement the following three changes together.

1. MULTIPLE BUSINESS SELECTION & SWITCHING

Users can have multiple businesses saved.

The current app should allow users to clearly select and switch between them.

My Businesses

Make every business card clickable.

Example:

My Businesses

┌─────────────────────────────┐
│ 👕 Clothing Store           │
│ Jaipur, Rajasthan           │
│ ₹15L annual turnover        │
│                             │
│ View Business →             │
└─────────────────────────────┘

┌─────────────────────────────┐
│ 🍽️ Restaurant               │
│ Jaipur, Rajasthan           │
│ ₹25L annual turnover        │
│                             │
│ View Business →             │
└─────────────────────────────┘

+ Add Another Business


When the user clicks a business:

Set it as the active business.

Navigate to its dashboard.

Load that business's complete BusinessProfile.

Recalculate/display its:

Overview

Compliance

Registrations

Loans & Benefits

Action Plan

Sources

Remove any data belonging to the previously selected business.

Create/use:

activeBusinessId


All dashboard pages must use the active business.

2. BUSINESS SWITCHER

Add a compact business switcher to the dashboard header.

Example:

TaxEase

[ 👕 Clothing Store ▼ ]


When clicked:

Your Businesses

✓ Clothing Store
  Restaurant
  Consulting Business

+ Add Business


Clicking another business must immediately switch the active profile and update the entire dashboard.

Do NOT reload the application unnecessarily.

3. PREVENT BUSINESS DATA MIXING

This is critical.

If the user has:

Business A
Clothing Store
₹15L turnover

Business B
Restaurant
₹25L turnover


Selecting Business B must show ONLY Business B's:

Turnover

Location

Employees

Registrations

Compliance

Benefits

Action plan

Sources

Do not retain information from Business A.

The dashboard should follow:

activeBusinessId
       ↓
BusinessProfile
       ↓
Analysis
       ↓
Dashboard


4. EMPTY BUSINESS STATE

If the user has no businesses:

Show:

You haven't added a business yet.

Button:

+ Add Your First Business

The button should open the existing business assessment flow.

5. FIX BUSINESS AGE INPUT

There is currently an error with the field asking how long the business has been running.

Replace it with a simple numeric input:

How long has your business been running?

[ 3 ] years


This means duration, NOT calendar year.

Do NOT use a date picker or year selector.

Requirements:

Whole numbers only

Minimum: 0

Maximum: 100

No decimals

No negative numbers

No letters

Empty value should not crash the app

0 must be allowed

Store as a number

Use:

businessAge: number | null


Valid:

0 ✓
1 ✓
3 ✓
25 ✓
100 ✓


Invalid:

-1 ✗
1.5 ✗
101 ✗
abc ✗


Error message:

Enter a whole number between 0 and 100.

6. OPTIONAL BUSINESS START YEAR

If the app already contains a business start year field, keep it separate from businessAge.

Use:

businessStartYear: number | null


It must:

Be 4 digits

Not be before 1900

Not be in the future

Be independent from businessAge

Do not confuse:

Business age = 3 years


with:

Business start year = 2023


7. REPLACE CITY INPUT WITH PINCODE

The business assessment currently asks the user to manually enter/select a city.

Remove the manual city input.

Instead ask:

Business Pincode

[ 302001 ]


The user enters a 6-digit Indian pincode.

After a valid pincode is entered, automatically determine and display:

City/Town

District

State

Example:

302001

📍 Jaipur
Jaipur District
Rajasthan


The user should NOT manually enter the city.

8. PINCODE VALIDATION

Accept:

Exactly 6 digits

Numbers only

Valid Indian pincode format

Examples:

302001 ✓
110001 ✓
400001 ✓


Invalid:

30200 ✗
3020011 ✗
ABC123 ✗


Show:

Enter a valid 6-digit Indian pincode.

Do not show an error while the user is still typing fewer than 6 digits. Validate when the input is complete.

9. PINCODE LOOKUP

Create a reusable service:

getLocationFromPincode(pincode)


Return:

interface PincodeLocation {
  pincode: string;
  city: string;
  district: string;
  state: string;
}


Example:

{
  "pincode": "302001",
  "city": "Jaipur",
  "district": "Jaipur",
  "state": "Rajasthan"
}


For now, use a mock/local lookup if a real API is not configured.

However, structure it so an external Indian pincode API can be connected later.

Do NOT create a huge hardcoded pincode database inside the frontend.

10. PINCODE LOADING STATE

After entering a valid 6-digit pincode:

302001

Finding your location...


Then display:

📍 Jaipur
Jaipur District
Rajasthan


If lookup fails:

We couldn't find this pincode. Please check the number and try again.

Allow the user to edit the pincode.

11. UPDATE BUSINESS PROFILE

The BusinessProfile should use pincode as the primary user-provided location.

Use:

interface BusinessProfile {
  id: string;

  businessName?: string;

  category: string;
  subcategory?: string;

  description: string;

  pincode: string;
  city?: string;
  district?: string;
  state?: string;

  annualTurnover?: number;
  monthlyRevenue?: number;

  employees?: number;

  businessAge?: number | null;
  businessStartYear?: number | null;

  businessStructure?: string;

  onlineSales?: boolean;
  interstateSales?: boolean;
  imports?: boolean;
  exports?: boolean;

  gstRegistered?: boolean;
  udyamRegistered?: boolean;

  existingRegistrations?: string[];
}


The user provides:

Pincode


The system derives:

City
District
State


12. LOCATION → ANALYSIS

The location must flow through the complete application:

Pincode
   ↓
City + District + State
   ↓
BusinessProfile
   ↓
Registration Engine
   ↓
Compliance Engine
   ↓
Scheme/Benefit Matching
   ↓
Dashboard


This is important because some registrations and government schemes can depend on location/state.

Do not assume the same rules apply everywhere.

13. BUSINESS DATA PERSISTENCE

When a business is created:

Create Business
      ↓
BusinessProfile
      ↓
Save Business
      ↓
Add to My Businesses
      ↓
Set activeBusinessId
      ↓
Open Dashboard


When switching:

Selected Business
      ↓
activeBusinessId
      ↓
Load BusinessProfile
      ↓
Run Analysis
      ↓
Update Dashboard


Do not use one global demo profile for every business.

14. IMPORTANT REFACTOR

The current application may contain hardcoded demo values.

Remove dependencies such as:

Bakery
Jaipur
₹12 lakh
3 employees


from UI/business logic.

The demo business should only be a sample BusinessProfile.

Every business must go through the same system:

BusinessProfile
      ↓
Analysis Engine
      ↓
AnalysisResult
      ↓
Dashboard


15. TEST THESE CASES

Before completing the changes, verify:

Multiple businesses

Create:

Business A

Clothing Store

3 years

₹15 lakh

Pincode 302001

Business B

Restaurant

1 year

₹20 lakh

Pincode 302001

Both appear under My Businesses.

Click Business A → only A's information appears.

Switch to Business B → dashboard completely updates to B.

Business age

Test:

0       → works
3       → works
100     → works
1.5     → validation error
-1      → validation error
101     → validation error
abc     → validation error
empty   → allowed without crashing


Pincode

Test:

302001  → location displayed
110001  → location displayed
400001  → location displayed
30200   → validation
3020011 → validation
ABC123  → validation


FINAL REQUIREMENT

Do not create a separate parallel implementation.

Modify and extend the existing TaxEase codebase.

The final architecture should support:

Multiple Businesses
        ↓
Select Active Business
        ↓
Business Profile
        ↓
Pincode → City/District/State
        ↓
Business Analysis
        ↓
Compliance + Registrations
        ↓
Loans + Benefits
        ↓
Personalized Action Plan


Keep the current TaxEase design and make these changes feel native to the existing application.

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://mybiz-navigator.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/ce0332d2-140c-428e-a27c-f509d399ed0a).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
