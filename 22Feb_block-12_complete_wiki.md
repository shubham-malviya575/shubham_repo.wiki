# Block 12 Buyer Onboarding (Output - Verified Buyer, Virtual Account created) and Moderation:   

## UC 12-1: Individual Onboarding as a Buyer  
_Actor(s): Buyer (Individual or Company Representative), System, Keycloak, KYC/KYB Provider_  

<ins>**Preconditions**:</ins>  
\- The user enters the platform's KYC form.  
\- The platform must be integrated with a KYC/KYB provider (e.g., Trulioo, Jumio, or Sumsub) to handle identity and document verification.  

<ins>**Postconditions**:</ins>  
\- The registered user is verified as a Buyer, and the Virtual Account is successfully created.  
\- Agreement acceptance is logged.  
\- The Buyer is allowed to send money to the platform.  
\- The Buyer gains access to buyer-specific features (e.g., Virtual Account statement, Platform’s IBAN, or features TBD).  

### Mockup Overview  
* Buyer Onboarding section in the Self-Service (**Divided into 4 Steps including company**)  
* Buyer Type (**Checkbox**): Individual, Company (Selecting "Company" activates 1 more step for company details)
* If Buyer Type = "Individual", So steps are below:

---  

## Step 1: Personal Information  
* **Progress Bar** (1 of 3 or 4 steps, depending on the choice of buyer type)
  
| Input  | Allowed Values  | Mandatory/Optional |  Comment/Validation |
|----------|----------|----------|----------|
| First Name   |Text  | Mandatory |  Length: 1-100 Character |
| Middle Name  | Text | Optional  | Length: 1-100 Character |
| Last Name | Text | Mandatory | Length: 1-100 Character |
| Email | Text | Mandatory | Must be a valid email format, Pre-filled (if available) but editable – Requires confirmation via email verification if changed before allowing submission |
| Gender |Dropdown List: <br>- Male <br>- Female <br>- Non-Binary <br>- Prefer not to say <br>- Other  | Mandatory |
| Date of Birth | Date Picker/Calendar | Mandatory | Must be between 18 and 100 years old|
| Citizenship | Dropdown list | Mandatory |  Selection via Country Code (All countries to show in dropdown) |
| Occupation | Dropdown List: <br>- Student <br>- Employed <br>- Self Employed<br>- Business/Entrepreneur <br>- Retired <br>- Unemployed | Mandatory | 

## Step 2: Contact & Legal Details 
* **Progress Bar** (2 of 3 or 4 steps, depending on the choice of buyer type)
 
| Input  | Allowed Values  | Mandatory/Optional |  Comment/Validation |
|----------|----------|----------|----------|
|Residential Address | 1. Street Name, Apartment/Suite, City, State, Country (Auto-filled - Select from Google Maps Suggestions - Editable if needed.) <br> 2."**Manually Enter Address**" **toggle**| Mandatory |
| Phone Number | Text Field, allow only one value <br> 1. Country Code (Dropdown List – Select Country Code) <br> 2. Mobile Number (Text Field – Must follow the format based on the selected country code) | Mandatory 
| Preferred Messaging App | Dropdown List – Allows up to 3 selections <br> 1. WhatsApp- "Use registered phone number for WhatsApp" (**Yes/No Toggle**) <br> - If "Yes" → Auto-fills the phone number field <br> - If "No" → Allows user to enter a different number <br> 2. Telegram (Requires Username Input – Text Field) <br> 3. Other (Requires Additional Input – Text Field for App Name + Username Input if applicable)   | Mandatory
| Source of Money | if "Individual" is selected – **Multi-Select Dropdown**,  small **popup or tooltip** explaining why this information is needed, Enabled only if choice of buyer type was ”Individual” <br>- Salary/Wages <br>- Business Income <br>- Pension <br> - Investments/Dividends <br>- Rental Income <br>- Family Support <br>- Other (Requires Additional Input) | Mandatory | **Other - Inheritance (example)** & 100 chars are the limit|
| Politically Exposed Person (PEP)| **Declaration Checkbox** <br>- Yes <br>- No  <br> “No” pre-filled, **Small popup or tooltip explaining** why this information is needed | Mandatory


