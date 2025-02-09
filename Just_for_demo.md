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
   - **Social Login (SSO):** Buttons like "Sign in with Google