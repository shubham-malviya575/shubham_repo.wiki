## UC 11-3: Registered User Logging In   
_Actor(s): Not Logged-in Registered User, System, Keycloak_  

<ins>**Goal**:</ins>  
To authenticate and grant access to a registered user through a Keycloak mechanism. This ensures that only authorized users can access their accounts and interact with the platform's features, such as viewing more details of acquisition options, (MVP2: and updating account settings according to UC 11-4).  

<ins>**Preconditions**:</ins>  
1. \ The user is registered in the system (UC 11-2 Unregistered User Registration), but not logged in.  
2. \ Keycloak is configured to allow manual and social login options.  

<ins>**Postconditions**:</ins>  
1. \ The user can access his accounts and interact with the platform's features, such as viewing more details of acquisition options.  
2. \ The user starts to register as a Buyer (create a platform’s Virtual Account).  

<ins>**Main Flow**:</ins>  
1. The registered user navigates to the system's login page.  
2. The front-end integrates with Keycloak and displays options for:  
   - Manual Login: form for entering email and password.  
   - Social Login (SSO): Buttons like "Sign in with Google" or "Sign in with Facebook", or “Sign in with Apple”.  
3. The user decides how to proceed (manual and social login options).  

<ins>**Mockup**:</ins>  
<--- Mockup Images or Representation Start Here --->  

***  

# Block 12 Buyer Onboarding (Output - Verified Buyer, Virtual Account created) and Moderation:   

## UC 12-1 – Individual Onboarding as a Buyer  
_Actor(s): Buyer (Individual or Company Representative), System, Keycloak, KYC/KYB Provider_  

<ins>**Preconditions**:</ins>  
1. \ The user enters the platform KYC form.  
2. \ The platform must be integrated with a KYC/KYB provider (e.g., Trulioo, Jumio, or Sumsub) to handle identity and document verification.  

<ins>**Postconditions**:</ins>  
1. \ Registered user is verified as a Buyer and the Virtual Account is successfully created.  
2. \ Agreement acceptance is logged.  
3. \ It is allowed to the Buyer to send his/her money to the platform.  
4. \ The Buyer gains access to buyer-specific features (e.g., Virtual Account statement, Platform’s IBAN or something else TBD).  

<ins>**Main Flow**:</ins>  
1. The registered user selects the “Register as Buyer” option.  
2. The user provides personal details (first_name, middle_name (optional), last_name, occupation (list of dropdown: student, laborer, manager, specialist), DOB, Citizenship, Address (street, city, state, postal_code, country), phone number (optionally multiple), Messenger(type), Source of money (salary). List will be added.  
3. The registered user submits the form.  
4. “Thank you” page.  
5. If the KYC Status is Verified - the user receives notification about successful registration.  
6. If verification fails - the user receives a letter from BM with a list of additional documents (refer to UC 42-1: Buyer's KYC/AML/Fraud Prevention Checks and Relationship Determination).