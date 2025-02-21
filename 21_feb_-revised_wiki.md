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

### Inputs  
1. **Residential Address** (Google Maps Library – Required):  
   - Street Name, Apartment/Suite, City, State, Country (Auto-filled from Google Maps Suggestions - Editable if needed)  
   - **"Manually Enter Address"** toggle  
2. **Phone Number** (Text Field, allows multiple entries):  
   - **Country Code** (Dropdown List – Select Country Code)  
   - **Mobile Number** (Text Field – Must follow the format based on the selected country code)  
3. **Preferred Messaging App** (Dropdown List – Allows up to 3 selections – Required):  
   - **WhatsApp**  
     - **"Use registered phone number for WhatsApp?"** (Yes/No Toggle)  
       - If "Yes" → Auto-fills the phone number field  
       - If "No" → Allows user to enter a different number  
   - **Telegram** (Requires Username Input – Text Field)  
   - **Other** (Requires Additional Input – Text Field for App Name + Username Input if applicable)   
---  

## Step 3: Investment & Legal Details  

### Inputs  
1. **Occupation** (Dropdown List – Required):  
   - Student  
   - Employed  
   - Self-Employed  
   - Business/Entrepreneur  
   - Retired  
   - Unemployed  
2. **Politically Exposed Person (PEP) Declaration** (Checkbox / Yes/No – Mandatory)  
3. **Investor Type** (Dropdown List):  
   - **Individual** 
   - Company  
     - (**Selecting "Company" activates “Role in the Company”**)  
     - (**Selecting "Individual" activates "Source of Money"**)  
4. **Source of Money** (Required if "Individual" is selected – Multi-Select Dropdown):  
   - Salary/Wages  
   - Business Income  
   - Pension  
   - Investments/Dividends  
   - Rental Income  
   - Family Support  
   - Other (Requires Additional Input)  
5. **Agreement Acknowledgment** (Checkbox – Accept Terms and Conditions - Mandatory)  
