
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>User Access Levels for Transfers</h1>

User Type | Allowed Actions
-- | --
Unregistered User | ❌ Cannot transfer funds. Must register first. Can browse properties (no detailed info)
Registered (No KYC, including KYC not started, KYC form not submitted, KYC pending) | ❌ Cannot transfer funds. View full property details. Must complete KYC verification.
Registered + KYC Verified | ✅ Can transfer money to the platform, can add tokens to the basket, but cannot invest yet.
Registered + KYC Verified + Capital on Platform | ✅ Can add tokens to the basket, can fully invest, trade, withdraw.

</body></html><!--EndFragment-->
</body>
</html>

***
# Block 11 User Registration (Output - validated email of user): 

## UC 11-1: Front page, List of available properties, Detailed view of particular property or project 

**Actor(s):** User, System  

<ins>**Goal:**</ins> 
Attract unregistered users to explore investment opportunities and encourage registration. Provide registered users access to property/project listings.  

<ins>**Preconditions:**</ins>  
- The user is not logged in to the system.  

<ins>**Postconditions:**</ins>  
- The user registers or logs in to gain access.  
- The user initiates a share purchase of a property/project.  

<ins>**Main Flow:**</ins>  
1. The unregistered user lands on the front page, which has property/project listings.  
2. The system detects unregistered status.  
3. The user presses the button **“View Details.”**  
4. The system navigates the user to the property detailed page.  
5. The user can explore all the details about a particular property/project.  
6. The user clicks **“Get Started,”** **“Purchase,”** or **“Login/Sign Up.”**  
7. A registration/login prompt appears.  

---  

## UC 11-2: Unregistered User Registration  

**Actor(s):** Unregistered User, System, Keycloak  

<ins>**Goal:**</ins>  
To guide unregistered users attempting to log in toward account registration through a Keycloak mechanism.  

<ins>**Preconditions:**</ins>  
- The user is not registered in the system.  
- Keycloak is configured to allow manual registration and registration through social login (SSO) options (e.g., Google, Facebook, Apple).  
- Keycloak is integrated with the system's login and registration flow.  

<ins>**Postconditions:**</ins>  
1. The user either:  
   - Successfully registers manually by entering their details (email and password).  
   - Chooses SSO, authenticates via an identity provider.  
2. An account is created in Keycloak.  

<ins>**Main Flow:**</ins>  
1. The unregistered user lands on the page.  
2. The system detects the unlogged status.  
3. The user presses the button **“Get Started,”** **“Purchase,”** or **“Login/Sign Up.”**  
4. A registration/login prompt appears; the system navigates the user to the registration page.  
5. The front-end integrates with Keycloak and displays options for:  
   - **Manual Registration:** A "Register" button leading to a form for entering email and password.  
   - **Social Login (SSO):** Buttons like "Sign in with Google," "Sign in with Facebook," or "Sign in with Apple."  
6. The user decides how to proceed:  

   **Option 1: Manual Registration with email and password**  
   - The user clicks the **"Register"** button and is redirected to the registration form.  
   - The user enters their email and password, submits the form including terms/conditions, and accepts for newsletter/email subscriptions (e.g., “By creating an account, you agree to the Terms of Service…”).  
   - After Keycloak verifies the email, the system redirects the user to the login page, where they can log in with their credentials.  

   **Option 2: Registration through Social Login (SSO)**  
   - The user selects a social login provider (e.g., "Sign in with Google," "Sign in with Facebook," or "Sign in with Apple").  
   - Keycloak redirects the user to the provider's authentication page.  
   - The user authenticates with the provider, and Keycloak retrieves their information (email and name).  
   - There must be terms/conditions, acceptance for newsletter/email subscriptions (e.g., “By creating an account, you agree to the Terms of Service…”).  
   - An account is automatically created in Keycloak. 
7. An account is automatically created in Keycloak. 
---  

## UC 11-3: Registered User Logging In  

**Actor(s):** Not Logged-in Registered User, System, Keycloak  

<ins>**Goal:**</ins>  
To authenticate and grant access to a registered user through a Keycloak mechanism. This ensures that only authorized users can access their accounts and interact with the platform's features, such as viewing more details of acquisition options.

<ins>**Preconditions:**</ins>  
- The user is registered in the system (UC 11-2: Unregistered User Registration), but not logged in.  
- Keycloak is configured to allow manual and social login options.  

<ins>**Postconditions:**</ins>  
- The user can access their accounts and interact with the platform's features, such as viewing more details of acquisition options.  
- The user starts to register as a Buyer (creating a platform’s Wallet).  

<ins>**Main Flow:**</ins>  
1. The registered user navigates to the system's login page.  
2. The front-end integrates with Keycloak and displays options for:  
   - **Manual Login:** A form for entering email and password.  
   - **Social Login (SSO):** Buttons like "Sign in with Google," "Sign in with Facebook," or "Sign in with Apple."  
3. The user decides how to proceed (manual or social login options).  

<ins>**Mockup**:</ins>  
![0](https://github.com/user-attachments/assets/01fcac03-991f-474a-9c31-33a346c6beea)
![1](https://github.com/user-attachments/assets/163d24a4-b6b9-4f10-a511-f1f7bced9c49)
![2](https://github.com/user-attachments/assets/84eee3a9-ecab-4893-bb63-07d481408206)
![image](https://github.com/user-attachments/assets/6ef2ae61-8a8b-455b-a4ec-7234d682e072)


***
# Block 12 Buyer Onboarding (Output - Verified Buyer, Wallet Created) and Moderation  

## UC 12-1: Individual Onboarding as a Buyer  

**Actor(s):** Buyer (Individual or Company Representative), System, Keycloak.

<ins>**Goal:**</ins>  
Ensure that only verified users proceed to the next stage (transfer money to the platform). Verified Buyers → Full investment privileges. Generate a Wallet that allows buyers to transfer funds to the platform. Enable buyers to track funds, invest in property tokens, and withdraw capital. Unverified Users → Limited access (can browse, but not invest/transfer money).  

<ins>**Preconditions:**</ins>  
- The user enters the platform KYC form.  

<ins>**Postconditions:**</ins>  
- Registered user is verified as a Buyer, and the Wallet is successfully created.  
- The Buyer is allowed to send money to the platform.  
- The Buyer gains access to buyer-specific features (e.g., Wallet statement, Platform’s IBAN, and everything that will be done while MVP1).  
- Alternatively, the User is rejected.  
- Alternatively, the User receives additional questions related to KYC-AML (UC 12-3).  

<ins>**Flow:**</ins>  
1. The registered user selects the **“Register as Buyer”** option.  
2. The user provides personal details (first_name, middle_name (optional), last_name, occupation (list of dropdown: student, labour, manager, specialist), DOB, Citizenship, Address (street, city, state, postal_code, country), phone number (optionally multiple), Messenger (type), Source of money (salary). The list can be added and/or modified further.  
3. The registered user submits the form.  
4. A **“Thank You”** page is displayed.  
5. If the KYC Status is Verified, the user receives notification about successful registration.  
6. If verification fails, the user receives the rejection letter (from BM in MVP1).  
7. If verification of the Buyer requires more information, the user receives the letter from BM with a list of additional documents (UC 42-1 Buyer's KYC/AML/Fraud Prevention Checks and Relationship Determination). 
---  

## Step 1: Personal Information  
* **Progress Bar** (1 of 3 steps, When the buyer type is Individual)
  
| Input  | Allowed Values  | Mandatory/Optional |  Comment/Validation |
|----------|----------|----------|----------|
| First Name   |Text  | Mandatory |- Names only allow letters(no numbers or special characters) <br> - minimum of 1 character and a maximum of 100  |
| Middle Name  | Text | Optional  |- Names only allow letters(no numbers or special characters) <br> - minimum of 1 character and a maximum of 100 |
| Last Name | Text | Mandatory | - Names only allow letters(no numbers or special characters) <br> - minimum of 1 character and a maximum of 100 |
| Email | Text | Mandatory | - Must be a valid email format, Pre-filled (if available) but editable – Requires confirmation via email verification if changed before allowing submission <br> - Email requires a minimum of 5 characters |
| Occupation | Dropdown List: <br>- Student <br>- Employed<br>-Business/Entrepreneur <br>- Retired <br>- Unemployed | Mandatory | 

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
1. Progress Bar (3 of 3 steps, When the buyer type is Individual)

2. Document Upload, Including:

| Input  | Allowed Values  | Mandatory/Optional |
|----------|----------|----------|
| Copy of Passport| JPG, PNG, PDF | Mandatory|
| Selfie with Passport | JPG, PNG | Mandatory| 

* Text: Document Verification Notice (informing users about verification requirements)
* Disclaimer next to the button: “By submitting you agree to the Terms of Service. For more…
* Button: Submit for Final Verification
3. The user submits the form.  
4. A “Thank You” page is displayed.  
5. If the KYC status is **Verified**, the user receives notification about the successful verification.  
6. If verification fails, the user receives a letter from BM with a list of additional documents (refer to UC 42-1: Buyer’s KYC/AML/Fraud Prevention). 

---  

## UC 12-2: Company Onboarding as a Buyer  

**Actor(s):** Buyer (Company, through Representative), System, Admin (for Manual Verification), Keycloak

<ins>**Goal:**</ins>  
KYB Verified Companies → Gain full investment privileges. A company-level Wallet is generated for fund deposits, withdrawals, and share purchases. This account is linked to the company and managed by authorized representatives.  

<ins>**Preconditions:**</ins>  
- The individual initiates the onboarding process but chooses the **“Add a Company as Buyer”** option.  

<ins>**Postconditions:**</ins>  
- Company and representatives are verified, and the Wallet of the Company is successfully created.  
- The Buyer is allowed to send money to the platform.  
- The user (company representative) gains access to buyer-specific features (e.g., Wallet statement, Platform’s IBAN, and everything that will be done while MVP1).  
- Alternatively, the User is rejected.  
- Alternatively, the User receives additional questions related to KYC-AML (UC 12-3).  

<ins>**Flow:**</ins>  
1. The registered user selects the **“Register as Buyer”** option and further selects the **“Add a Company as Buyer”** option.  
2. Providing individual data is according to mockups for onboarding as a Buyer.  
3. After the User provides Individual details, the process does not finish but continues with specific steps of company registration.  
4. The user provides details of the company (name, registration code, etc. - the list is in mockups for onboarding).  
5. The user submits the form.  
6. If the KYB Status is Verified, the user receives notification about the successful registration of the company.  
7. If verification fails, the user receives the rejection letter (from BM in MVP1).  
8. If verification of the Buyer requires more information - the user receives the letter from BM with a List of additional documents UC 42-1 Buyer's KYC/AML/Fraud Prevention Checks and Relationship Determination.
***

## Step 3: Company Details 
* **Progress Bar** (3 of 4 steps, When the buyer type is Company)
 
| Input  | Allowed Values  | Mandatory/Optional | Comment/Validation | 
|----------|----------|----------|----------|
| Role in the Company | Multi-Select Dropdown List <br>- Founder / Co-Founder <br>- CEO / Executive <br>- Board Member <br>- Authorized Representative <br>- Beneficial Owner <br>- Employee / Manager <br>- Other| Mandatory |- If the user selects "Beneficial Owner," their info is pre-filled later If the user selects another role, they can still add Beneficial Owners manually in Step 3 <br> - If user selects "Other", Requires Additional Input|
| Company Name | Text | Mandatory |- Company names can contain letters, numbers, ampersands (&), and hyphens (-). <br> - minimum of 1 character and a maximum of 100 |
| Registration Number | Text | Mandatory| - Registration Numbers are strictly alphanumeric <br> - minimum of 1 character and a maximum of 100 |
| Date of Registration | Date Field | Mandatory | Select from Date Picker Dropdown|
| Legal Form | Dropdown List: <br>- Corporation <br>- LLC <br>- Non-Profit <br>- Private <br>- Public <br>- Other | Mandatory| Selection of Other (Requires Additional Input), Example: Other - "Government Agency"|
| Industry | Dropdown list: <br>- Agriculture & Forestry/Wildlife <br>- Business & Information <br> - Construction/Utilities/Contracting <br>- Education  <br>- Finance & Insurance  <br>- Food & Hospitality  <br>- Health & Services  <br>- Motor Vehicle/Transportation  <br>- Natural Resources/Environmental  <br>- Real Estate & Housing <br>- Safety, Security & Legal <br>- Other | Mandatory | Selection of Other (Requires Additional Input), Example: Other - "Manufacturing & Production"|
| Country of Incorporation | Dropdown List | Mandatory | 
| Registered Business Address |  1. Street Name, Apartment/Suite, City, State, Country (Auto-filled - Select from **Google Maps Suggestions** - Editable if needed.) <br> 2."**Manually Enter Address**" **toggle**| Mandatory |
| Principal Place of Business Address | **Checkbox "Same as Registered Business Address"** <br> - **If checked**, the system copies the registered business address to this field; Text Field – Required if different from Registered Address  <br> - **If unchecked**, the user is required to enter a different principal place of business address. <br>- **Principal Place of Business Address** (**Google Maps Library**): <br>- Street Name, Apartment/Suite, City, State, Country (Auto-filled - Select from Google Maps Suggestions - Editable if needed.) <br>- Manually Enter Address toggle (Allows manual input if **Google Maps** doesn’t provide the right data) | Mandatory 
| Source of Money | Dropdown List  <br>- Operational Revenue <br>- Equity Funding <br>- Bank Loan & credit line <br>-Beneficial Owner Loan <br>- Other |Mandatory| Multiple Selections Allowed, small popup or tooltip explaining why this information is needed <br>- If Other Selected, Required Additional Input, Example: Other- Grants & Subsidies|
| Beneficial Owners | **Auto-Fill & Manual Entry Allowed:** <br>1. If the user selects "**Beneficial Owner**" from the field “**Role in the Company**”, they don’t need to enter their details again, their info is pre-filled. <br> 2. If there are **multiple Beneficial Owners**, the user can add more manually <br>-**Full Name** (Auto-filled if applicable, Otherwise Text Field - Required) <br> - **Date of Birth** (Auto-filled if applicable, Otherwise Datepicker - Required) <br>- **Citizenship** (Auto-filled if applicable, Otherwise Dropdown List – Required) <br>- **Politically Exposed Person** (Checkbox Yes/No – Mandatory, “No” pre-filled, Small popup or tooltip explaining why this information is needed.)| Mandatory| **+ Add another Beneficial Owner** (Allows multiple entries for additional owners)|

## Step 4: Last step for Company (**MVP2**)  
1. Progress Bar (4 of 4 steps, When the buyer type is Company)

2. Document Upload, Including:

| Input  | Allowed Values  | Mandatory/Optional |
|----------|----------|----------|
| Copy of Passport| JPG, PNG, PDF | Mandatory|
| Selfie with Passport | JPG, PNG | Mandatory| 

* Text: Document Verification Notice (informing users about verification requirements)
* Disclaimer next to the button: “By submitting you agree to the Terms of Service. For more…
* Button: Submit for Final Verification

3. The user submits the form.  
4. A “Thank You” page is displayed.  
5. If the KYB status is **Verified**, the user receives notification about the successful registration of the company.  
6. If verification fails, the user receives a letter from BM with a list of additional documents (refer to UC 42-1: Buyer’s KYC/AML/Fraud Prevention).  


***

# Block 13: Money Transactions and Monitoring (Self-Service)  

## UC 13-1: Manual Money Transaction to Platform  

**Actor(s):** Buyer (User), Financial Institution, System (Platform)  

<ins>**Goal:**</ins>  
Allow a user to manually transfer funds to their Wallet using various payment methods.  

<ins>**Preconditions:**</ins>  
- The platform supports manual bank transfers or other offline payment methods.  
- The Buyer has passed the KYC/AML process, and the Wallet is registered and has a unique reference ID (refer to UC 12-1 Individual Onboarding, UC 12-2 Company Onboarding, UC 32-1, -2, -3 Support for Buyer Onboarding).  
- The Buyer initiates to deposit into their Wallet (option 1) or to purchase a property (option 2).  

<ins>**Postconditions:**</ins>  
- The Buyer (optionally) notifies the Platform about the amount deposited.  
- The Buyer initiates the manual transaction outside the platform (e.g., via a bank).  
- The received money is reflected in the Buyer’s account (Individual or Company).  

<ins>**Main Flow:**</ins>  
1. The Buyer accesses payment information through **“Credit Wallet”** (option 1) or through **“Purchase a Property”** (option 2).  
2. The Front End provides **detailed instructions for manual payment**.  
3. The Front End displays **manual payment instructions**, including:  
   - Money amount that the Buyer intends to transfer (optionally to put the transaction in “awaiting order” related to a particular Wallet).  
   - Bank account details for the transfer.  
   - Reference ID that must be included in the payment.  
4. NB! In the case of Option 2, the process should logically combine the purchase of a property with providing detailed payment information.  
5. The Buyer completes the payment manually outside the Platform.  
6. The system updates the Buyer’s account balance in Self-Service.  

---  

## UC 13-3: Transactions Statement Without Filtering  

**Actor(s):** Buyer, System (Platform), Ledger  

<ins>**Goal:**</ins>  
Provide the buyer with a consolidated transactions statement showing all money inflows and outflows, acquisitions, rental income, sale income, platform fees, and the balance of money and properties (including projects).  

<ins>**Preconditions:**</ins>  
- The buyer must have an active account on the platform (UC 12-1, -2 Buyer Onboarding).  
- The buyer can make financial and operational transactions according to Blocks 13, 14.  

<ins>**Postconditions:**</ins>  
- The system demonstrates in the Front End recorded financial and operational transactions associated with the buyer’s **Wallet **and their activity in the Property (including projects) market.  
- The buyer observes an unfiltered list of all transactions and up-to-date information for all transaction categories in their **Wallet**.  
- Transactions include a detailed description and at least four columns with figures: inflows to Wallet, outflows from Wallet, balance of Wallet, and balance of acquisitions (highlighting which balance is influenced by the transaction).  

<ins>**Main Flow:**</ins>  
1. The buyer navigates to the **Transaction Statement** page.  
2. The system displays the full list of transactions in chronological order, including:  
   - Transaction date.  
   - Description (e.g., "Rental Income", "Property Acquisition", etc.).  
3. The system retrieves all transactions related to the buyer, including:  
   - **Inflow Transactions:**  
     - Deposited money from the Buyer’s bank account.  
     - Rental income received.  
     - Sale income from sold properties and projects.  
   - **Outflow Transactions:**  
     - Acquisitions of property and project shares.  
     - Platform fees and charges.  
     - Withdrawals from the platform.  
4. For every transaction, the Buyer sees a transaction record with the following details for each property:  
   - Description, e.g., “Rental Income for Property A” (Property name), with a link to the property/project.  
   - Amount credited to/debited from the account.  
5. The system displays the balance of the Wallet after the last transaction, highlighting the balance affected by the transaction (money balance or property balance), e.g., by color, bold font, or +/- signs.  
6. The buyer cannot download the statement in MVP1 stage.  
7. The buyer can download the statement in a standard format (e.g., PDF or CSV)

---  
## UC 13-5: Buyer Receives Income on the Platform from Rent  

**Actor(s):** Buyer, System (Platform), Ledger  

<ins>**Goal:**</ins>  
Ensure the buyer receives rental income from their property shares into their Wallet.  

<ins>**Preconditions:**</ins>  
- The Buyer must have completed UC 14-1: Purchase shares of property or a project that later becomes a rental property, meaning the buyer must own shares in one or more properties generating rental income.  
- The Buyer must meet UC 33-5: Change of ownership with principle "token vs money."  
- The property rental contract is ACTIVE (if not, the Buyer will not receive rental income).  
- The platform must calculate the buyer’s share of rental income based on the amount of their tokens (**ownership percentage, proportion**).  

<ins>**Postconditions:**</ins>  
- UC 33-15: Rental Income Distribution (deposited) to the Buyer as Token owner.  
- UC 13-3: Rental income is demonstrated in the Buyer statement.  
- The ledger is updated with distribution records.  

**Note: Solutions related to business model:**  
- It has been decided to distribute the rental income on the date of rental payment according to the rental contract, regardless of the actual receipt of the payment (to avoid questions from buyers like “where is my money?” or “what do you do to receive the rental payment debt”).  
- The Platform assumes all utility costs, regardless of the property's rental status. To cover these costs, we should define the ratio of the division of rental income (see the handout of the business model).  

<ins>**Main Flow:**</ins>  
1. The buyer navigates to the **Transaction Statement** page, where they can observe the rental income distribution (detailed description in UC 13-3).  

---  

## UC 13-7: Money Transfer from Platform's Account to Buyer's Bank Account (EUR or USD)  

**Actor(s):** Buyer, Business Manager (BM), Financial Institution, Platform  

<ins>**Goal:**</ins>  
Facilitate withdrawals of funds by the buyer from their Wallet to their personal bank account.  

<ins>**Preconditions:**</ins>  
- The buyer must have completed **UC 13-1 and UC 33-1**: Money transaction to the platform.  
- The buyer must have sufficient funds in their Wallet.  
- The buyer must have an approved (linked) EUR/USD bank account for withdrawals.  

<ins>**Postconditions:**</ins>  
- The funds are transferred to the buyer’s bank account.  
- Information about the transfer is demonstrated in the statement (**UC 13-3**).  
- The ledger is updated with records.  

<ins>**Main Flow:**</ins>  
1. The buyer selects **Withdraw Funds** and specifies the amount that is equal to or lower than the amount in their Wallet.  
2. The front-end demonstrates the transfer (as per** UC 13-3**).  
3. The front-end sends a command to the core system to transfer the funds to the buyer’s linked bank account.  

***
# Block 14: Acquiring Shares of Property (Output - Shares of property successfully acquired either by pressing the “Purchase” button directly or through the Basket)
## UC 14-1: Purchase Shares of Property or Project Stage YY from Token "Treasury" in Self-Service (Including Repurchase of Profits)  

<ins>**Preconditions:**</ins>  
- The Buyer is logged in.  
- The Buyer has sufficient funds in their platform’s Wallet (refer to UC 13-1: Manual Money transaction to platform).  
- The platform has available shares for purchase in the Token Treasury.  

<ins>**Postconditions:**</ins>  
- The Buyer successfully acquires shares of a property or project.  
- The Buyer receives a confirmation of ownership (or rights to ownership, TBD).  

<ins>**Main Flow:**</ins>  
1. The Buyer navigates to a list of acquisition options.  
2. The system displays available properties or project stages with active share offerings.  
3. The Buyer selects the desired Property or Project Stage YY:  
   - The Buyer chooses a property or project stage they wish to purchase.  
   - The system displays details, including:  
     - Share price.  
     - Number of available shares.  
     - Expected returns/profit model.  
     - Conditions of earnings, exit, and contract terms.  

4. Buyer Specifies Purchase Amount (can be **whole number and fraction** value) & Chooses Purchase Method:  
   - The **Buyer inputs the number of shares** they wish to acquire.  
   - The **system calculates the total cost** based on the selected shares.  
   - The Buyer chooses **between two purchasing** options:  
     - **a) Direct Purchase:**  
       - The Buyer **presses the "Purchase" button** immediately.  
       - The system prompts the Buyer to confirm or modify the purchase before proceeding.  
     - **b) Basket Purchase:**  
       - The Buyer **adds shares to the Basket** instead of purchasing immediately.  
       - The Buyer reviews the Basket before proceeding.  
       - The system presents basket details, allowing for edits or removal of shares before confirming the purchase.  

5. **Transaction Processing:**  
   - **After the Buyer confirms the purchase, the system reserves the shares for up to 2 minutes** to complete the payment process.  
   - The system **re-checks share availability** at checkout before finalizing the transaction.  
   - The platform **deducts the required amount** from the Buyer’s balance.  
   - The system:  
     - Processes the payment.  
     - Generates a **share certificate or proof** of ownership.  
     - Updates the Buyer’s account with the acquired shares.  

<ins>**Variations & Exceptions:**</ins>  
- **Insufficient Funds:** If the Buyer’s balance is insufficient, the system prompts them to add funds before completing the purchase.  
- **Share Unavailability:** If selected shares are no longer available at checkout, the system notifies the Buyer and removes unavailable shares from the Basket.  
- **Payment Failure:** If payment fails within the 2-minute reservation window due to network or transaction issues, the shares are returned to the Token Treasury but remain in the Buyer's Basket for another attempt.  
- **System Error in Share Issuance:** If there is an internal system failure during share allocation, the system logs the issue and notifies the Buyer of the delay or retry option.  

---  

## UC 14-2: Demonstration of Information Related to Property or Project Including Status  

<ins>**Preconditions:**</ins>  
- The Buyer is logged in.  
- The Buyer has completed at least one share purchase (refer to** UC 14-1**: Purchase SHARES of Property or Project Stage YY from Token "Treasury" in Self-Service).  
- The Self-Service has the relevant property/project information.  

<ins>**Postconditions:**</ins>  
- The Buyer successfully views comprehensive information about a property or project.  
- The system presents real-time or periodic updates on project progress/status.  
- The Buyer can view financial insights and share value trends (if applicable).  

<ins>**Main Flow:**</ins>  
1. The Buyer accesses the **Self-Service Portal** (account dashboard) and selects a **Portfolio** view.  
2. The system retrieves and displays relevant data (purchased shares).  
3. **System Displays Key Information:** Similar to the landing page and property detailed page, with additional status and financial data:  
   - Metadata from Inputs for Sprint 3 & 4.  
   - Data related to ownership of shares.  
   - Data related to previous earnings.  
   - Data related to expected earnings.  

4. **User Interacts with Data:**  
   - The Buyer can filter properties and projects according to the landing page (all / properties / projects).  
   