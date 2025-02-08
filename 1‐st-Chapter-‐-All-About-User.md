# Block 11 User Registration (Output - validated email of user):
## UC 11-1 Unregistered User Registration
_Actor(s): User, System_

<ins>**Goal**:</ins>  
To attract unregistered users to buy shares of property, demonstrate profitability of investments and evoke the desire to register on the platform to receive restricted info.

<ins>**Preconditions**:</ins>   
\- The user is not registered / not logged in the system.

<ins>**Postconditions**:</ins>  
\- Unregister User pushes a button “Register” or “Purchase ”.  
\- Register User pushes a button to sign in for participation in acquisition of new properties and projects.

<ins>**Main Flow**:</ins>
1.	The Unregistered user gathers information related to possibilities of purchasing the shares of property, returns and risks, and clarifies next steps.
2.	The Registered user observes new properties and/or projects.

***

## UC 11-2 Unregistered User Registration
_Actor(s): Unregistered User, System, Keycloak_  

<ins>**Goal**:</ins>  
To guide unregistered users attempting to log in toward account registration through a Keycloak mechanism.   

<ins>**Preconditions**:</ins>   
\- The user is not registered in the system.  
\- Keycloak is configured to allow manual registration and registration through social login (SSO) options (e.g., Google, Facebook, Apple).  
\- Keycloak is integrated with the system's login and registration flow.  

<ins>**Postconditions**:</ins>  
\- The user either:  
        - Successfully registers manually by entering his details (email and password).  
        - Chooses SSO, authenticates via an identity provider.  
\- An account is created in Keycloak.  

<ins>**Main Flow**:</ins>   
1. The unregistered user navigates to the system's registration page.  
2. The front-end integrates with Keycloak and displays options for:   
   &emsp; &emsp; &emsp; a. **Manual Registration:** A "Register" button leading to a form for entering email and password.  
   &emsp; &emsp; &emsp; b. **Social Login (SSO):** Buttons like "Sign in with Google" or "Sign in with Facebook", or “Sign in with Apple”.  
3. The user decides how to proceed    
&emsp; &emsp; **Option 1:** Manual Registration with email and password   
&emsp; &emsp; &emsp; &emsp; - The user clicks the "Register" button and is redirected to the registration form.  
&emsp; &emsp; &emsp; &emsp; - The user enters his email and password, submits the form including terms/conditions, acceptance for newsletter/ email subscriptions (e.g. “By creating an account, you agree to the Terms of Service. For more…”).   
&emsp; &emsp; &emsp; &emsp; - After the Keycloak verifies the email the system redirects the user to the login page, where he can log in with his credentials.   
&emsp; &emsp; **Option 2:** Registration through Social Login (SSO)    
&emsp; &emsp; &emsp; &emsp; - The user selects a social login provider (e.g., "Sign in with Google" or "Sign in with Facebook", or “Sign in with Apple”).   
&emsp; &emsp; &emsp; &emsp; - Keycloak redirects the user to the provider's authentication page.   
&emsp; &emsp; &emsp; &emsp; - The user authenticates with the provider, and Keycloak retrieves their information (email and name).   
&emsp; &emsp; &emsp; &emsp; - There must be terms/conditions, acceptance for newsletter/ email subscriptions (e.g. “By creating an account, you agree to the Terms of Service. For more…”).   
4. An account is automatically created in Keycloak.
***
## UC 11-3: Registered User Logging In  
**Actor(s):** Not Logged-in Registered User, System, Keycloak  

<ins>**Goal**:</ins>  
To authenticate and grant access to a registered user through the Keycloak mechanism. This ensures that only authorized users can access their accounts and interact with the platform's features, such as viewing more details of acquisition options, and updating account settings according to UC 11-4.  

<ins>**Preconditions**:</ins>  
1. The user is registered in the system (as per UC 11-2: Unregistered User Registration), but not currently logged in.  
2. Keycloak is configured to allow both manual and social login options.  

<ins>**Postconditions**:</ins>  
1. The user can access their account and interact with the platform's features, such as viewing more details of acquisition options.  
2. The user initiates the registration process as a Buyer (creating a platform’s Virtual Account).  

<ins>**Main Flow**:</ins>  
1. The registered user navigates to the system's login page.  
2. The front-end integrates with Keycloak and displays options for:  
   - **Manual Login:** A form for entering email and password.  
   - **Social Login (SSO):** Buttons like "Sign in with Google", "Sign in with Facebook", or “Sign in with Apple”.  
3. The user decides how to proceed between the manual and social login options.

<ins>**Mockup**:</ins>  
![0](https://github.com/user-attachments/assets/01fcac03-991f-474a-9c31-33a346c6beea)
![1](https://github.com/user-attachments/assets/163d24a4-b6b9-4f10-a511-f1f7bced9c49)
![2](https://github.com/user-attachments/assets/84eee3a9-ecab-4893-bb63-07d481408206)

***

# Block 12 Buyer Onboarding (Output - Verified Buyer, Virtual Account created) and Moderation: 

## UC 12-1: Individual Onboarding as a Buyer  
**Actor(s):** Buyer (Individual or Company Representative), System, Keycloak, KYC/KYB Provider  

<ins>**Preconditions**:</ins>  
1. The user enters the platform's KYC form.  
2. The platform must be integrated with a KYC/KYB provider (e.g., Trulioo, Jumio, or Sumsub) to handle identity and document verification.  

<ins>**Postconditions**:</ins>  
1. The registered user is verified as a Buyer, and the Virtual Account is successfully created.  
2. Agreement acceptance is logged.  
3. The Buyer is allowed to send money to the platform.  
4. The Buyer gains access to buyer-specific features (e.g., Virtual Account statement, Platform’s IBAN, or features TBD).  

<ins>**Main Flow**:</ins>  
1. The registered user selects the “Register as Buyer” option.  
2. The user provides personal details:  
   - First Name  
   - Middle Name (optional)  
   - Last Name  
   - Occupation (dropdown options: student, laborer, manager, specialist)  
   - Date of Birth (DOB)  
   - Citizenship  
   - Address (street, city, state, postal code, country)  
   - Phone Number (optionally multiple)  
   - Messenger Type  
   - Source of Money (e.g., salary. List to be added)  
3. The registered user submits the form.  
4. A “Thank You” page is displayed.  
5. If the KYC status is **Verified**, the user receives notification about successful registration.  
6. If verification fails, the user receives a letter from BM with a list of additional documents (refer to UC 42-1: Buyer's KYC/AML/Fraud Prevention Checks and Relationship Determination).  

***  

## UC 12-2: Company Onboarding as a Buyer  
**Actor(s):** Buyer (Company, through Representative), System, Admin (for manual verification), Keycloak, KYC/KYB Provider  

<ins>**Preconditions**:</ins>  
1. The individual user is onboarded (as per UC 12-1: Individual Onboarding as a Buyer).  
2. The platform must be integrated with a KYC/KYB provider (e.g., Trulioo, Jumio, or Sumsub) to handle identity and document verification.  

<ins>**Postconditions**:</ins>  
1. The company and its representatives are verified, and the Company's Virtual Account is successfully created.  
2. Agreement acceptance is logged.  
3. The user (company representative) gains access to buyer-specific features (e.g., Virtual Account statement, Platform’s IBAN, or features TBD).  

<ins>**Main Flow**:</ins>  
1. The user selects the “Add a Company as Buyer” option.  
2. The user provides details of the company:  
   - Name  
   - Registration Code  
   - Type  
   - Date of Registration (DOR)  
   - Representatives  
   - Beneficial Owner  
   - Juridical and Operational Address (street, city, state, postal code, country)  
   - Phone Number (optionally multiple)  
   - Email (optionally multiple)  
   - Source of Money (details to be provided)  
3. The user submits the form.  
4. A “Thank You” page is displayed.  
5. If the KYB status is **Verified**, the user receives notification about the successful registration of the company.  
6. If verification fails, the user receives a letter from BM with a list of additional documents (refer to UC 42-1: Buyer’s KYC/AML/Fraud Prevention).
***  
# Block 13: Money Transactions and Monitoring (Self-Service)  

## UC 13-1: Manual Money Transaction to Platform  
**Actor(s):** Buyer, System, BM Administrator  

<ins>**Preconditions**:</ins>  
1. The Buyer’s Virtual Account is registered and has a unique reference ID (as per UC 12-1: Buyer Onboarding, UC 32-1: Support for Buyer Onboarding).  
2. The system provides manual payment instructions instead of an automated payment gateway.  
3. The platform supports manual bank transfers or other offline payment methods.  
4. The BM administrator is responsible for verifying payments and updating user accounts.  

<ins>**Postconditions**:</ins>  
1. The user receives detailed instructions on how to transfer money to the platform manually.  
2. The user initiates the manual transaction outside the platform (e.g., via a bank).  
3. An administrator verifies the transaction and manually updates the user’s balance.  
4. The ledger is updated with records.  

<ins>**Main Flow**:</ins>  
1. The user navigates to the Money Transactions section in the self-service portal.  
2. The system displays manual payment instructions, including:  
   - Bank account details for transfer  
   - Reference ID that must be included in the payment  
3. The user completes the payment manually.  
4. After BM approves and updates the user’s balance in the system, the ledger is updated with records.  
5. The system updates the user’s account balance in Self-Service.  

***  

## UC 13-3 Transactions statement without filtering (money in / out, acquisitions rental income /sale income / platform fees).
**Actor(s):** Buyer, System (Platform)  

<ins>**Goal**:</ins>  
Provide the buyer with a consolidated transactions statement showing all money inflows and outflows, acquisitions, rental income, sale income, and platform fees.  

<ins>**Preconditions**:</ins>  
1. The buyer must have an active account on the platform (as per UC 12-1: Buyer Onboarding).  
2. The system must have recorded financial transactions associated with the buyer’s Virtual Account.  
3. The buyer must have access to the transaction history page or statement feature in his Self-Service.  

<ins>**Postconditions**:</ins>  
1. The buyer receives a detailed, unfiltered list of all transactions in his Virtual Account.  
2. The statement reflects accurate and up-to-date information for all transaction categories.  

<ins>**Main Flow**:</ins>  
1. The buyer logs into his account and navigates to the Transaction Statement page.  
2. The system retrieves all transactions related to the buyer, including:  
   - **Inflow Transactions:**  
     - Rental income received.  
     - Sale income from sold properties.  
   - **Outflow Transactions:**  
     - Acquisitions of property shares.  
     - Platform fees and charges.  
     - Withdrawals from the platform.  
3. The system displays the full list of transactions in chronological order, including:  
   - Transaction date.  
   - Description (e.g., "Rental Income," "Property Acquisition").  
   - Amount (positive or negative).  
   - Balance after each transaction.  
4. The buyer can download the statement in a standard format (e.g., PDF or CSV) if needed.  

***  

## UC 13-5: Buyer Receives Income on the Platform from Rent  
**Actor(s):** Buyer, System (Platform)  

<ins>**Goal**:</ins>  
Ensure the buyer receives rental income from his property shares into his platform account.  

<ins>**Preconditions**:</ins>  
1. UC 13-1: Money Transaction to Platform.  
2. UC 33-5: Change of Ownership with Principle "Token vs Money".  
3. The buyer must own shares in one or more properties generating rental income.  
4. The property must have generated income for the relevant period (e.g., monthly or quarterly).  
5. The platform must calculate the buyer’s share of rental income based on his token’s amount (ownership percentage, proportion).  

<ins>**Postconditions**:</ins>  
1. UC 33-15: Rental Income Distribution to Token Owners.  
2. The buyer/token owner receives his share of rental income as a credit to his platform’s Virtual Account.  
3. The transaction is recorded in the buyer’s transaction history.  
4. The ledger is updated with distribution records.  

<ins>**Main Flow**:</ins>  
1. The buyer logs into his account and navigates to the Transaction Statement page.  
2. The buyer sees the rental income for each property.  
3. The buyer sees a transaction record with the following details:  
   - Transaction date.  
   - Property name.  
   - Description (e.g., “Rental Income for Property A”).  
   - Amount credited to the account.  

***  

## UC 13-7: Money Transfer from Platform's Account to Buyer's Bank Account (EUR or USD)  
**Actor(s):** Buyer, BM, Financial Institution, Platform  

<ins>**Goal**:</ins>  
Facilitate withdrawals of funds by the buyer from his Virtual Account to his personal bank account.  

<ins>**Preconditions**:</ins>  
1. UC 13-1: Money Transaction to Platform.  
2. The buyer must have sufficient funds in his platform’s Virtual Account.  
3. The buyer must have provided a valid EUR/USD bank account for withdrawals.  

<ins>**Postconditions**:</ins>  
1. The funds are transferred to the buyer’s bank account.  
2. The ledger is updated with records.  
3. Information of a transfer can be seen in a statement (as per UC 13-3).  

<ins>**Main Flow**:</ins>  
1. The buyer selects Withdraw Funds and specifies the amount that is equal to or lower than the balance in the buyer’s Virtual Account.  
2. The front-end displays the transfer information (as per UC 13-3).  
3. The front-end sends a command to the core for transferring the funds to the buyer’s linked bank account.  

---  

# Block 14. Signing the contract (Output - signed contract, successfully acquired Share of property), Selfservice:

## UC 14-1: Purchase Shares of Property or Project Stage YY from Token "Treasury" in Self-Service (Including Repurchase of Profits)  
**Actor(s):** Buyer, System  

<ins>**Preconditions**:</ins>  
1. The Buyer is logged in.  
2. The user has sufficient funds in their platform’s Virtual Account (as per UC 13-1: Manual Money Transaction to Platform).  
3. The platform has available shares for purchase in the Token Treasury.  

<ins>**Postconditions**:</ins>  
1. The Buyer successfully acquires shares of a property or project.  
2. The user receives a confirmation of ownership (or rights to ownership, TBD).  

<ins>**Main Flow**:</ins>  
1. The Buyer accesses the Self-Service Portal and navigates to a list of acquisition options.  
2. The system displays available properties or project stages with active share offerings.  
3. The user selects Property or Project Stage YY:  
   - The user chooses a property or project stage they wish to invest in.  
   - The system displays details, including:  
     - Share price  
     - Number of available shares  
     - Expected returns/profit model  
     - Contract terms  
4. The user specifies the purchase amount:  
   - The user inputs the number of shares they wish to purchase.  
   - The system calculates the total cost and deducts the required amount from the Buyer’s balance.  
5. Contract Signing & Confirmation:  
   - The system generates a contract agreement that the Buyer must review.  
   - The user digitally signs the contract via an electronic signature tool or accepts the terms TBD.  
   - The system records the transaction and issues a share certificate or equivalent proof of ownership.  
   - A confirmation email is sent to the user.  
6. A share certificate is added to the Buyer’s Self-Service account.  
***
## UC 14-2: Demonstration of Information Related to Property or Project, Including Status  
**Actor(s):** Buyer, System  

<ins>**Preconditions**:</ins>  
1. The Buyer is logged in.  
2. UC 14-1: Purchase Shares of Property or Project Stage YY from Token "Treasury" in Self-Service.  
3. The Self-Service has the relevant property/project information.  

<ins>**Postconditions**:</ins>  
1. The Buyer successfully views comprehensive information about a property or project.  
2. The system presents real-time or periodic updates on project progress/status.  
3. The user can view financial insights and share value trends (if applicable).  

<ins>**Main Flow**:</ins>  
1. The user accesses the Self-Service Portal and selects a Portfolio view.  
2. The system retrieves and displays relevant data.  
3. The system displays key information, including:  
   - **General details:** Location, description, ownership structure.  
   - **Financial data:** Investment costs, share prices, expected returns.  
   - **Project progress:** Construction updates, timelines, milestones.  
   - **Legal & compliance documents:** Contracts, permits, regulatory status.  
   - **Market trends & valuation reports:** Current and projected property value.  
4. User interacts with data:  
   - The user can filter/view different information sections.  
   - If updates are available, the system highlights recent changes.  
5. User downloads reports or contracts:  
   - The user can download legal documents, financial reports, or investment statements.  
   - If required, the user may request manual updates or additional insights from customer support.
