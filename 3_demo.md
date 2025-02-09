# Block 11: User Registration (Output - validated email of user)  

## UC 11-1: Unregistered User Registration  
_Actor(s): User, System_  

<ins>**Goal**:</ins>  
To attract unregistered users to buy shares of property, demonstrate the profitability of investments, and evoke the desire to register on the platform to receive restricted info.  

<ins>**Preconditions**:</ins>  
\- The user is not registered / not logged into the system.  

<ins>**Postconditions**:</ins>  
\- Unregistered user pushes a button “Register” or “Purchase.”  
\- Registered user pushes a button to sign in for participation in the acquisition of new properties and projects.  

<ins>**Main Flow**:</ins>  
1. The unregistered user gathers information related to possibilities of purchasing shares of property, returns and risks, and clarifies next steps.  
2. The registered user observes new properties and/or projects.  

***  

## UC 11-2: Unregistered User Registration  
_Actor(s): Unregistered User, System, Keycloak_  

<ins>**Goal**:</ins>  
To guide unregistered users attempting to log in toward account registration through a Keycloak mechanism.  

<ins>**Preconditions**:</ins>  
\- The user is not registered in the system.  
\- Keycloak is configured to allow manual registration and registration through social login (SSO) options (e.g., Google, Facebook, Apple).  
\- Keycloak is integrated with the system's login and registration flow.  

<ins>**Postconditions**:</ins>  
\- The user either:  
   - Successfully registers manually by entering their details (email and password).  
   - Chooses SSO and authenticates via an identity provider.  
\- An account is created in Keycloak.  

<ins>**Main Flow**:</ins>  
1. The unregistered user navigates to the system's registration page.  
2. The front-end integrates with Keycloak and displays options for:  
   &emsp; &emsp; &emsp; a. **Manual Registration:** A "Register" button leading to a form for entering email and password.  
   &emsp; &emsp; &emsp; b. **Social Login (SSO):** Buttons like "Sign in with Google," "Sign in with Facebook," or “Sign in with Apple.”  
3. The user decides how to proceed:  
   &emsp; &emsp; **Option 1:** Manual Registration with email and password  
   &emsp; &emsp; &emsp; &emsp; - The user clicks the "Register" button and is redirected to the registration form.  
   &emsp; &emsp; &emsp; &emsp; - The user enters their email and password, submits the form including terms/conditions, and accepts for newsletter/email subscriptions (e.g., “By creating an account, you agree to the Terms of Service...”).  
   &emsp; &emsp; &emsp; &emsp; - After Keycloak verifies the email, the system redirects the user to the login page, where they can log in with their credentials.  
   &emsp; &emsp; **Option 2:** Registration through Social Login (SSO)  
   &emsp; &emsp; &emsp; &emsp; - The user selects a social login provider (e.g., "Sign in with Google," "Sign in with Facebook," or “Sign in with Apple”).  
   &emsp; &emsp; &emsp; &emsp; - Keycloak redirects the user to the provider's authentication page.  
   &emsp; &emsp; &emsp; &emsp; - The user authenticates with the provider, and Keycloak retrieves their information (email and name).  
   &emsp; &emsp; &emsp; &emsp; - There must be terms/conditions, and acceptance for newsletter/email subscriptions (e.g., “By creating an account, you agree to the Terms of Service...”).  
4. An account is automatically created in Keycloak.