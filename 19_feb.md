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