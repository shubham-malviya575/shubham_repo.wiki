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
The Buyer Onboarding Form is divided into three steps for individuals and an additional two steps for companies.  

---  

## Step 1: Personal Information  
  
  | Input  | Allowed Values  | Mandatory/Optional |  Comment |
|----------|----------|----------|----------|
| First Name   |Text, length- 30 Character   | Mandatory |  
| Middle Name  | Text, length- 30 Character   | Optional  |
| Last Name | Text, length- 30 Character | Mandatory | 
| Email | Text Field | Mandatory | Must be a valid email format and Pre-filled but editable – Requires confirmation via email verification if changed |
| Gender | Male, Female, Non-Binary , Prefer not to say | Mandatory | Other (Selecting "Other" enables an additional text field for input) |
| Date of Birth | Date Picker/Calendar | Mandatory | Must be between 18 and 100 years old|
| Citizenship | Select Country Code (Dropdown list) | Mandatory | 
---  

## Step 2: Contact & Address Details  
| Input  | Allowed Values  | Mandatory/Optional |  
|----------|----------|----------|
|Residential Address | 1.Auto-filled from Google Maps Suggestions  <br> 2.Manually Enter Address- Street Name, Apartment/Suite, City, State, Country | Mandatory | 
| Phone Number | Text Field, allows multiple entries <br> 1. Country Code (Dropdown List – Select Country Code) <br> 2. Mobile Number (Text Field – Must follow the format based on the selected country code) | Mandatory 
| Preferred Messaging App | Dropdown List – Allows up to 3 selections <br> 1. WhatsApp- "Use registered phone number for WhatsApp" (Yes/No Toggle) <br> - If "Yes" → Auto-fills the phone number field <br> - If "No" → Allows user to enter a different number <br> 2. Telegram (Requires Username Input – Text Field) <br> 3. Other (Requires Additional Input – Text Field for App Name + Username Input if applicable)   | Mandatory
---  

## Step 3: Investment & Legal Details  
| Input  | Allowed Values  | Mandatory/Optional |  
|----------|----------|----------|
| Occupation | Dropdown List <br> - Student, Employed, Self-Employed, Business/Entrepreneur, Retired, Umemployed | Mandatory |
| Politically Exposed Person (PEP) | Checkbox <br> - Yes <br> - No | Mandatory |
| Investor Type | Dropdown List <br> 1. Individual <br> 2. Company <br> - Selecting "Company" activates “Role in the Company" <br> - Selecting "Individual" activates "Source of Money" | Mandatory |
| Source of Money | Required if "Individual" is selected – Multi-Select Dropdown <br> - Salary/Wages  <br> - Business Income <br> - Pension  <br> -Investments/Dividends  <br> - Rental Income  <br> - Family Support <br> -  Other (Requires Additional Input) | Mandatory |
| Agreement Acknowledgment | Checkbox <br> - Accept Terms and Conditions | Mandatory | 
 

## Button: 
"Submit the Form / Proceed with Verification" (Enabled only after required fields are completed and agreement is acknowledged.)
## Error Messages:
1. “This field is required” (For all mandatory fields if left blank.)
1. “Age must be between 18 and 100.” (Validation on Date of Birth field.)
1. “Phone number length is incorrect.” (Validation based on country-specific phone number format, if possible.)

