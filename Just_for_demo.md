## UC 11-3: Registered User Logging In  
_Actor(s): Not Logged-in Registered User, System, Keycloak_  

<ins>**Goal**:</ins>  
To authenticate and grant access to a registered user through the Keycloak mechanism. This ensures that only authorized users can access their accounts and interact with the platform's features, such as viewing more details of acquisition options and updating account settings according to UC 11-4.  

<ins>**Preconditions**:</ins>  
\- The user is registered in the system (as per UC 11-2: Unregistered User Registration), but not currently logged in.  
\- Keycloak is configured to allow both manual and social login options.  

<ins>**Postconditions**:</ins>  
\- The user can access their account and interact with the platform's features, such as viewing more details of acquisition options.  
\- The user initiates the registration process as a Buyer (creating a platform’s Virtual Account).  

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
_Actor(s): Buyer (Individual or Company Representative), System, Keycloak, KYC/KYB Provider_  

<ins>**Preconditions**:</ins>  
\- The user enters the platform's KYC form.  
\- The platform must be integrated with a KYC/KYB provider (e.g., Trulioo, Jumio, or Sumsub) to handle identity and document verification.  

<ins>**Postconditions**:</ins>  
\- The registered user is verified as a Buyer, and the Virtual Account is successfully created.  
\- Agreement acceptance is logged.  
\- The Buyer is allowed to send money to the platform.  
\- The Buyer gains access to buyer-specific features (e.g., Virtual Account statement, Platform’s IBAN, or features TBD).  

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
## UC 12-2: Company Onboarding as a Buyer  
_Actor(s): Buyer (Company, through Representative), System, Admin (for manual verification), Keycloak, KYC/KYB Provider_  

<ins>**Preconditions**:</ins>  
\- The individual user is onboarded (as per UC 12-1: Individual Onboarding as a Buyer).  
\- The platform must be integrated with a KYC/KYB provider (e.g., Trulioo, Jumio, or Sumsub) to handle identity and document verification.  

<ins>**Postconditions**:</ins>  
\- The company and its representatives are verified, and the Company's Virtual Account is successfully created.  
\- Agreement acceptance is logged.  
\- The user (company representative) gains access to buyer-specific features (e.g., Virtual Account statement, Platform’s IBAN, or features TBD).  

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


