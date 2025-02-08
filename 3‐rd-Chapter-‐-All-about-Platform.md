# Block 31: User Registration  

## UC 31-1 Acquisition options list, with limited access to some info, available to User (remark - after User becomes registered User he will see everything). AK checked 
**Actor(s):** Unregistered User, System  
**Goal:** Display a list of acquisition options with limited information to unregistered users (to spark interest and motivate registration). NB! The same page is displayed to registered users.  

<ins>**Preconditions**:</ins>  
1. The user is unauthenticated (not logged into the platform).  
2. The back-end supports fetching and serving limited acquisition options for unauthenticated users.  

<ins>**Postconditions**:</ins>  
1. The Unregistered User chooses a process of registration/acquisition (button) to further receive access to the list of properties and projects (UC 31-2) containing additional description (visible/limited information TBD).  
2. Previously Registered users choose a process of logging in to get access for acquisition of new projects or properties.  
3. The back-end directs the user to the process of registration or logging in.  

<ins>**Main Flow**:</ins>  
1. If the user is unauthenticated, the back-end applies access control policies and shows a list of acquisition options with limited descriptions.  
2. When the user clicks on an acquisition option to view more details, the system shows a message prompting the user to authenticate via manual registration or social login.  

---  

## UC 31-2: Support for Registration (with Email Validation)  
**Actor(s):** Unregistered User, System, Keycloak  
**Goal:** Automate the registration process with email validation and error handling for duplicate accounts or invalid data.  

<ins>**Preconditions**:</ins>  
1. UC 11-2: Unregistered User Registration, UC 11-3: Registered User Logging in.  
2. The Unregistered user chooses to register, login, or purchase, pushing the appropriate button.  
3. The user is unauthenticated (not registered into the platform).  
4. The system is integrated with Keycloak for authentication and access control.  
5. Keycloak is configured to offer both manual registration and social login (SSO) options.  

<ins>**Postconditions**:</ins>  
1. The user’s email address is validated successfully.  
2. Alternatively, SSO identification is validated successfully.  
3. Errors during registration (e.g., duplicate accounts, invalid email format) are handled, and the user is notified with clear messages.  
4. After successful registration, the back-end provides access to the full, detailed list of acquisition options.  

<ins>**Main Flow**:</ins>  
1. The unregistered user navigates to the system's login page.  
2. The user chooses manual registration or registration through social login (SSO).  
3. Keycloak verifies email (manual registration) or receives email from the identity provider (SSO).  
4. An account is automatically created in Keycloak.  
5. The user can log in with email and password OR through SSO.  
6. The authenticated user can now view detailed acquisition data.  

---  

## UC 31-3: Support with Keycloak for Logging in of Registered User  
**Actor(s):** User, System, Keycloak  
**Goal:** Authenticate a registered user through a Keycloak mechanism and grant access to their accounts and interact with the platform's features, such as viewing more details of acquisition options.  

<ins>**Preconditions**:</ins>  
1. UC 11-2: Unregistered User Registration, UC 11-3: Registered User Logging in.  
2. The Registered user chooses to register, login, or purchase, pushing the appropriate button.  
3. The user is registered but not logged into the platform.  
4. The system is integrated with Keycloak for authentication and access control.  
5. Keycloak is configured to offer either manual or social login (SSO) options.  

<ins>**Postconditions**:</ins>  
1. After successful authentication, the back-end provides access to the full, detailed list of acquisition options.  

<ins>**Main Flow**:</ins>  
1. The registered user navigates to the system's login page.  
2. The user chooses manual or social login (SSO).  
3. The authenticated user can now view detailed acquisition data.  

---  

## UC 31-4: Support of Account Updates through Back-office  
**Actor(s):** Registered User, System, Keycloak, BM  
**Goal:** Allow back-office managers (BM - MVP1) to update user account information (Note: registered users can do that in MVP2).  

<ins>**Preconditions**:</ins>  
1. UC 31-2: Support with Keycloak of Registration or Logging in.  
2. UC 41-1: Manual support of account updates.  

<ins>**Postconditions**:</ins>  
1. The user’s updated account information is validated and saved successfully.  
2. After a successful user account update, the back-end provides data to the front end.  

<ins>**Main Flow**:</ins>  
1. The BM navigates to the user's account settings in the back-office (BO).  
2. Keycloak enables the BM to modify details (e.g., name, address, email) and validates the inputs in real-time.  
3. Keycloak saves the changes upon successful validation.  
4. The system updates data in User’s Self-Service (FrontEnd).

*** 
# Block 32: User Onboarding and Moderation  

**NOTE:** Please check this “MUST HAVE” OF KYC/AML.  

## UC 32-1: Support for Individual Buyer Onboarding  
**Actor(s):** Buyer, System, Keycloak, External KYC/KYB/AML Provider  
**Goal:** Automate the registration of an individual user as a Buyer (Virtual Account creation) and initial KYC/KYB/AML compliance checks.  

<ins>**Preconditions**:</ins>  
1. UC 11-2, UC 11-3: User is registered or logged in.  
2. The user has started the Buyer’s Virtual Account creation process on the platform (UC 12-1 – Buyer Onboarding by selecting the “Register as Buyer” option).  
3. The platform must be integrated with a KYC/KYB/AML provider (e.g., Trulioo, Jumio, or Sumsub) to handle identity and document verification.  

<ins>**Postconditions**:</ins>  
1. The Buyer is verified, and the buyer's Virtual Account is created and linked with their submitted KYC/AML documents.  
2. The system confirms that initial compliance requirements are met.  
3. Alternatively, the Buyer is rejected because they haven't passed the KYC/AML process.  

<ins>**Main Flow**:</ins>  
1. Buyer provides (submits the Buyer’s registration form) personal details (first_name, middle_name (optional), last_name, occupation (list of dropdown: student, labour, manager, specialist), DOB, Address (street, city, state, postal_code, country), phone number (optionally multiple), Number, Messenger (type), Source of money (salary, etc.) during the onboarding process. List will be clarified.  
2. Keycloak sends the data to an external KYC/KYB/AML provider (e.g., Shufti Pro, Jumio) for identity verification and AML checks.  
3. The system notifies the user of pending verification.  
4. The external provider verifies the documents and returns the compliance status.  
5. If verification is successful, Keycloak updates the User account and sets the KYC Status to Verified.  
6. The system creates the buyer’s Virtual Account and grants access to buyer functionalities.  
7. The system sends notification to the user about successful registration.  
8. If automatic verification fails:  
   - The system updates the user’s status.  
   - Flags the account with unresolved issues.  
   - In unclear cases, sends notification to BM for manual review (UC 32-3).  
9. BackEnd: UC 32-3 Buyer's KYC/KYB/AML/Fraud prevention checks (compliance), determination of relationship between person and company, request for additional information in case of higher-risk Buyer and/or initial data is not enough for compliance.  
10. BackOfficeManager: UC 42-1 Buyer's KYC/KYB/AML/Fraud Prevention Checks and Relationship Determination. Request additional information in case of higher-risk Buyer and/or initial data is not enough for compliance.  

---  
## UC 32-2: Support for Company Buyer Onboarding  

**Actor(s):** Buyer, System, Keycloak, External KYC/KYB/AML Provider  
**Goal:** Automate the registration of the Company as a Buyer (company’s Virtual Account creation) and initial KYC/KYB/AML compliance checks.  

<ins>**Preconditions**:</ins>  
1. UC 12-1 – Individual Onboarding as a Buyer, UC 32-1: Support for Individual Buyer onboarding.  
2. After the Individual User is onboarded, the user has started the Company registration as a Buyer (company’s Virtual Account creation process) on the platform (UC 12-2 – Company Onboarding as a Buyer) by selecting the “Register Company as Buyer” option.  
3. The platform must be integrated with a KYC/KYB/AML provider (e.g., Trulioo, Jumio, or Sumsub) to handle identity and document verification.  

<ins>**Postconditions**:</ins>  
1. The Company is registered as a Buyer, and the Company’s buyer Virtual Account is created and linked with their submitted KYB/AML documents.  
2. Alternatively, the Buyer is rejected because they haven't passed the KYC/AML process.  
3. The system confirms that initial compliance requirements are met.  

<ins>**Main Flow**:</ins>  
1. The Onboarded Buyer provides (submits the registration form) company details (name, reg.code, type, DOR, representatives, beneficial owner, Juridical and Operational Address (street, city, state, postal_code, country), phone number (optionally multiple), email (optionally multiple), Source of money (..., etc.) during the Company onboarding process.  
2. Keycloak sends the data to an external KYC/KYB/AML provider (e.g., Shufti Pro, Jumio) for company details (incl. representatives) verification and UBO (Ultimate Beneficial Owner) checks.  
3. The system notifies the user of pending verification.  
4. The external provider verifies the documents and returns the compliance status.  
5. If verification is successful:  
   - Keycloak updates the User account and sets the KYB Status to Verified.  
   - The system creates the Company’s buyer Virtual Account and grants access to buyer functionalities.  
   - The system sends notification to the user about successful registration.  
6. If verification fails, the system:  
   - Updates the user’s status.  
   - Flags the account with unresolved issues.  
   - Sends notification to BM for manual review.  
7. BackEnd: UC 32-3 Buyer's KYC/KYB/AML/Fraud prevention checks (compliance), determination of relationship between person and company, request for additional information in case of higher-risk Buyer and/or initial data is not enough for compliance.  
8. BackOfficeManager: UC 42-1 Buyer's KYC/KYB/AML/Fraud Prevention Checks and Relationship Determination. Request additional information in case of higher-risk Buyer and/or initial data is not enough for compliance.  

---  

## UC 32-3 Buyer's KYC/KYB/AML/Fraud prevention checks (compliance), determination of relationship between person and company, Request of additional information in case of higher-risk Buyer and/or initial data is not enough for compliance 
**Actor(s):** Buyer, BM, System, Keycloak, External KYC/KYB/AML Provider  
**Goal:** Ensure compliance by verifying the buyer’s identity, conducting fraud checks, and determining their relationship with a company.  

<ins>**Preconditions**:</ins>  
1. UC 32-1: Support for Individual Buyer onboarding.  
2. UC 32-2: Support for Company Buyer onboarding.  
3. Initial verification fails for higher-risk Buyer.  
4. The system allows updating of the user's account details and documents.  

<ins>**Postconditions**:</ins>  
1. Additional information is requested manually by BM.  
2. The system is pending for additional information from the User or External KYC/KYB/AML Provider.  

<ins>**Main Flow**:</ins>  
1. BM checks manually if data is correct and unresolved issues, verifies, or validates provided information or documents.  
2. BM provides a list of additional information or documents to the user through the system (e.g., new link for verification through External KYC/KYB/AML Provider).  
3. The system saves the changes.  
4. The system allows BM to set a task/reminder for verifying receipt of the information or documents.  
5. The task is saved to BM Tasks/Dashboard.  
6. UC 32-4: Support for Buyer account updating.
## UC 32-4: Support for Buyer Account Updating  

**Actor(s):** Buyer, BM, System, Keycloak, External KYC/KYB/AML Provider  
**Goal:** Ensure compliance by verifying the buyer’s identity, conducting fraud checks, and determining their relationship with a company.  

<ins>**Preconditions**:</ins>  
1. UC 32-3: Buyer's KYC/KYB/AML/Fraud prevention checks (compliance), determination of relationship between person and company, request for additional information in case of higher-risk Buyer and/or initial data is not enough for compliance.  
2. UC 42-2: Manual Buyer account updating.  
3. The system is pending for additional information from the User or External KYC/KYB/AML Provider.  
4. The system allows updating of the user's account details and documents.  

<ins>**Postconditions**:</ins>  
1. Additional information or documents are provided to BM/Platform.  
2. Relationship ascertaining or termination between Individual Buyer and Company Buyer (KYB).  
3. The system updates the buyer’s profile to reflect their compliance status (e.g., “Verified Buyer” or “Rejected”).  

<ins>**Main Flow**:</ins>  
1. The system receives information or documents from the User or External KYC/KYB/AML Provider.  
2. The system sends notification to BM for manual review.  
3. The system enables BM to modify:  
   - Details (e.g., KYC, KYB, AML, etc.)  
   - The user’s status  
   - Unflag account manually  
   - Validates the inputs in real time.  
4. The system saves the changes upon successful validation.  
5. The system notifies the BM with a message: “Information has been updated successfully.”  
6. If all flags and issues are resolved, the system assigns the Buyer role to the user.  

---  

# Block 33: Financial Transactions, Ledger, and Monitoring  

## UC 33-1: Manual Money Transfer to Platform's Account  

**Actor(s):** Buyer, Financial Institution, Platform  
**Goal:** Allow buyers to deposit money into the platform’s account to purchase shares.  

<ins>**Preconditions**:</ins>  
1. The buyer must have an active Virtual Account on the platform (UC 12-1: Buyer Onboarding, UC 32-1: Support for Buyer onboarding).  
2. The system provides manual payment instructions instead of an automated payment gateway.  
3. BM is responsible for verifying payments and updating user accounts.  

<ins>**Postconditions**:</ins>  
1. The user initiates the manual transaction outside the platform (e.g., via a bank).  
2. An administrator verifies the transaction and manually updates the user’s balance.  
3. The buyer’s funds are credited to their platform Virtual Account.  
4. A ledger entry records the deposit.  

<ins>**Main Flow**:</ins>  
1. The platform receives the payment from the buyer.  
2. BM manually checks the bank account records.  
3. If the payment matches, the BM approves and updates the user’s balance in the system.  
4. Once approved, the system updates the Buyer’s Virtual Account balance.
***
## UC 33-2 Money transfer from platform's account to buyers account EUR or USD (UC written by AK)  

**Actor(s):** Buyer, BM, Financial Institution, Platform  
**Goal:** Facilitate withdrawals of funds by buyer from the platform to their personal bank accounts.  

<ins>**Preconditions**:</ins>  
1. UC 13-1; UC 33-1: Money transaction to platform.  
2. The buyer must have sufficient funds in their platform Virtual Account.  
3. The buyer must have provided a valid EUR/USD bank account for withdrawals.  

<ins>**Postconditions**:</ins>  
1. The funds are transferred to the buyer’s bank account.  
2. Appropriate calculations are done.  
3. Confirmation of funds transferred is received from the bank or from BO (Back Office).  
4. Information of a transfer can be seen in a statement (UC 43-XX).  
5. The ledger is updated with a withdrawal record.  

<ins>**Main Flow**:</ins>  
1. The core receives a command from the front-end to withdraw funds with a specified amount to the previously confirmed Buyer’s bank account.  
2. The core validates that sufficient funds are available in the buyer’s Virtual Account and deducts the withdrawal amount from the Buyer’s funds.  
3. The core sends a command to BO to transfer funds (MVP1) and to the bank to create a payment slip. In any case, payment in the bank should be separately confirmed by BM (probably, MVP2) (UC for BO to create a task for payment).  
4. Transfer of funds is confirmed either by information received from BO (MVP1) or through an API connection with the bank (probably, MVP2).  
5. The ledger is updated with the withdrawal details, and the buyer is notified.  

---  

## UC 33-4: Payments from Platform for Property, Project, or Maintenance (Facility Bills)  

**Actor(s):** Platform Admin, Property Manager, Platform  
**Goal:** Enable the platform to pay property-related expenses using funds from the platform's Internal Virtual Account.  

<ins>**Preconditions**:</ins>  
1. ! +task for BO: uploaded property.  
2. The platform has sufficient funds allocated for property-related payments.  
3. Payment recipients (e.g., vendors, maintenance companies) are registered in the system.  

<ins>**Postconditions**:</ins>  
1. Payments are made, and transactions are recorded in the Ledger.  
2. Related properties or projects have their financial records updated.  

<ins>**Main Flow**:</ins>  
1. The admin initiates a payment request for property/project/maintenance expenses.  
2. The system processes the payment using the platform’s funds.  
3. The ledger records the transaction with:  
   - Property/project ID.  
   - Payment type (e.g., maintenance, facility bill).  
   - Amount and recipient details.