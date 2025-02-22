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

### Main Flow Overview:  
* The user selects the Buyer Type from a checkbox featuring two available options: "Individual" and "Company".
* If the buyer type is an "**Individual**", please adhere to the following three steps for the onboarding process.

---  

## Step 1: Personal Information  
* **Progress Bar** (1 of 3 steps, When the buyer type is Individual)
  
| Input  | Allowed Values  | Mandatory/Optional |  Comment/Validation |
|----------|----------|----------|----------|
| First Name   |Text  | Mandatory |- Names only allow letters(no numbers or special characters) <br> - minimum of 1 character and a maximum of 100  |
| Middle Name  | Text | Optional  |- Names only allow letters(no numbers or special characters) <br> - minimum of 1 character and a maximum of 100 |
| Last Name | Text | Mandatory | - Names only allow letters(no numbers or special characters) <br> - minimum of 1 character and a maximum of 100 |
| Email | Text | Mandatory | - Must be a valid email format, Pre-filled (if available) but editable – Requires confirmation via email verification if changed before allowing submission <br> - Email requires a minimum of 5 characters |
| Gender |Dropdown List: <br>- Male <br>- Female <br>- Non-Binary <br>- Prefer not to say <br>- Other  | Mandatory |
| Date of Birth | Date Picker/Calendar | Mandatory | Must be between 18 and 100 years old|
| Citizenship | Dropdown list | Mandatory |  Selection via Country Code (All countries to show in dropdown) |
| Occupation | Dropdown List: <br>- Student <br>- Employed <br>- Self Employed<br>- Business/Entrepreneur <br>- Retired <br>- Unemployed | Mandatory | 

## Step 2: Contact & Legal Details 
* **Progress Bar** (2 of 3 steps, When the buyer type is Individual)
 
| Input  | Allowed Values  | Mandatory/Optional |  Comment/Validation |
|----------|----------|----------|----------|
|Residential Address | 1. Street Name, Apartment/Suite, City, State, Country (Auto-filled - Select from Google Maps Suggestions - Editable if needed.) <br> 2."**Manually Enter Address**" **toggle**| Mandatory |
| Phone Number | Text Field <br> 1. Country Code (Dropdown List – Select Country Code) <br> 2. Mobile Number (Text Field – Must follow the format based on the selected country code) | Mandatory | - Phone Numbers only accept digits <br> - Allow only one value|
| Preferred Messaging App | Dropdown List – Allows up to 3 selections <br> 1. WhatsApp- "Use registered phone number for WhatsApp" (**Yes/No Toggle**) <br> - If "Yes" → Auto-fills the phone number field <br> - If "No" → Allows user to enter a different number <br> 2. Telegram (Requires Username Input – Text Field) <br> 3. Other (Requires Additional Input – Text Field for App Name + Username Input if applicable)   | Mandatory
| Source of Money | if "Individual" is selected – **Multi-Select Dropdown**,  small **popup or tooltip** explaining why this information is needed, Enabled only if choice of buyer type was ”Individual” <br>- Salary/Wages <br>- Business Income <br>- Pension <br> - Investments/Dividends <br>- Rental Income <br>- Family Support <br>- Other (Requires Additional Input) | Mandatory | **Other - Inheritance (example)** & 100 chars are the limit|
| Politically Exposed Person (PEP)| **Declaration Checkbox** <br>- Yes <br>- No  <br> “No” pre-filled, **Small popup or tooltip explaining** why this information is needed | Mandatory

## Step 3: Last step for Individual (**MVP2**) 
* Progress Bar (3 of 3 steps, When the buyer type is Individual)

* Document Upload, Including:

| Input  | Allowed Values  | Mandatory/Optional |
|----------|----------|----------|
| Copy of Passport| JPG, PNG, PDF | Mandatory|
| Selfie with Passport | JPG, PNG | Mandatory| 

* Text: Document Verification Notice (informing users about verification requirements)
* Disclaimer next to the button: “By submitting you agree to the Terms of Service. For more…
* Button: Submit for Final Verification
***
## UC 12-2: Company Onboarding as a Buyer  
_Actor(s): Buyer (Company, through Representative), System, Admin (for manual verification), Keycloak, KYC/KYB Provider_  

<ins>**Preconditions**:</ins>  
\- The individual user is onboarded (as per UC 12-1: Individual Onboarding as a Buyer).  
\- The platform must be integrated with a KYC/KYB provider (e.g., Trulioo, Jumio, or Sumsub) to handle identity and document verification.  

<ins>**Postconditions**:</ins>  
\- The company and its representatives are verified, and the Company's Virtual Account is successfully created.  
\- Agreement acceptance is logged.  
\- The user (company representative) gains access to buyer-specific features (e.g., Virtual Account statement, Platform’s IBAN, or features TBD).  

### Main Flow Overview:   
* The user selects the Buyer Type from a checkbox featuring two available options: "Individual" and "Company".
* If the ****buyer type is classified as "Company,"**** please complete the **First two aforementioned steps of UC 12-1**. Following that, an additional step is outlined below:

## Step 3: Company Details 
* **Progress Bar** (3 of 4 steps, When the buyer type is Company)
 
| Input  | Allowed Values  | Mandatory/Optional | Comment/Validation | 
|----------|----------|----------|----------|
| Role in the Company | Multi-Select Dropdown List <br>- Founder / Co-Founder <br>- CEO / Executive <br>- Board Member <br>- Authorized Representative <br>- Beneficial Owner <br>- Employee / Manager <br>- Other| Mandatory |- If the user selects "Beneficial Owner," their info is pre-filled later If the user selects another role, they can still add Beneficial Owners manually in Step 3 <br> - If user selects "Other", Requires Additional Input|
| Company Name | Text | Mandatory |- Company names can contain letters, numbers, ampersands (&), and hyphens (-). <br> - minimum of 1 character and a maximum of 100 |
| Registration Number | Text | Mandatory| - Registration Numbers are strictly alphanumeric <br> - minimum of 1 character and a maximum of 100 |
| Date of Registration | Date Field | Mandatory | Select from Date Picker Dropdown|
| Legal Form | Dropdown List: <br>- Corporation <br>- LLC <br>- Non-Profit <br>- Private <br>- Public <br>- Other | Mandatory| Selection of Other (Requires Additional Input), Example: Other - "Government Agency"|
| Industry | Dropdown list: <br>- Agriculture & Forestry/Wildlife <br>- Business & Information <br> - Construction/Utilities/Contracting <br>- Education  <br>- Finance & Insurance  <br>- Food & Hospitality  <br>- Gaming  <br>- Health & Services  <br>- Motor Vehicle  <br>- Natural Resources/Environmental <br>- Personal Services <br>- Real Estate & Housing <br>- Safety, Security & Legal <br>- Transportation <br>- Other | Mandatory | Selection of Other (Requires Additional Input), Example: Other - "Manufacturing & Production"|
| Website| Text | Optional | - minimum of 1 character and a maximum of 100  <br> - Must be a **Valid URL Format** - Auto-add https://
| Country of Incorporation | Dropdown List | Mandatory | 
| Registered Business Address |  1. Street Name, Apartment/Suite, City, State, Country (Auto-filled - Select from **Google Maps Suggestions** - Editable if needed.) <br> 2."**Manually Enter Address**" **toggle**| Mandatory |
| Principal Place of Business Address | **Checkbox "Same as Registered Business Address"** <br> - **If checked**, the system copies the registered business address to this field; Text Field – Required if different from Registered Address  <br> - **If unchecked**, the user is required to enter a different principal place of business address. <br>- **Principal Place of Business Address** (**Google Maps Library**): <br>- Street Name, Apartment/Suite, City, State, Country (Auto-filled - Select from Google Maps Suggestions - Editable if needed.) <br>- Manually Enter Address toggle (Allows manual input if **Google Maps** doesn’t provide the right data) | Mandatory 
| Source of Money | Dropdown List  <br>- Operational Revenue <br>- Equity Funding <br>- Bank Loan & credit line <br>-Beneficial Owner Loan <br>- Other |Mandatory| Multiple Selections Allowed, small popup or tooltip explaining why this information is needed <br>- If Other Selected, Required Additional Input, Example: Other- Grants & Subsidies|
| Beneficial Owners | **Auto-Fill & Manual Entry Allowed:** <br>1. If the user selects "**Beneficial Owner**" from the field “**Role in the Company**”, they don’t need to enter their details again, their info is pre-filled. <br> 2. If there are **multiple Beneficial Owners**, the user can add more manually <br>-**Full Name** (Auto-filled if applicable, Otherwise Text Field - Required) <br> - **Date of Birth** (Auto-filled if applicable, Otherwise Datepicker - Required) <br>- **Citizenship** (Auto-filled if applicable, Otherwise Dropdown List – Required) <br>- **Politically Exposed Person** (Checkbox Yes/No – Mandatory, “No” pre-filled, Small popup or tooltip explaining why this information is needed.)| Mandatory| **+ Add another Beneficial Owner** (Allows multiple entries for additional owners)|

## Step 4: Last step for Company (**MVP2**)  
* Progress Bar (4 of 4 steps, When the buyer type is Company)

* Document Upload, Including:

| Input  | Allowed Values  | Mandatory/Optional |
|----------|----------|----------|
| Copy of Passport| JPG, PNG, PDF | Mandatory|
| Selfie with Passport | JPG, PNG | Mandatory| 

* Text: Document Verification Notice (informing users about verification requirements)
* Disclaimer next to the button: “By submitting you agree to the Terms of Service. For more…
* Button: Submit for Final Verification
***
 
