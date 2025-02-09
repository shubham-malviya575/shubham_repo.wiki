# Block 31: User Registration  

## UC 31-1 Acquisition options list, with limited access to some info, available to User (remark - after User becomes registered User he will see everything). AK checked 
_Actor(s): Unregistered User, System_  

<ins>**Goal**:</ins>  
Display a list of acquisition options with limited information to unregistered users (to spark interest and motivate registration). NB! The same page is displayed to registered users.  

<ins>**Preconditions**:</ins>  
\- The user is unauthenticated (not logged into the platform).  
\- The back-end supports fetching and serving limited acquisition options for unauthenticated users.  

<ins>**Postconditions**:</ins>  
\- The Unregistered User chooses a process of registration/acquisition (button) to further receive access to the list of properties and projects (UC 31-2) containing additional description (visible/limited information TBD).  
\- Previously Registered users choose a process of logging in to get access for acquisition of new projects or properties.  
\- The back-end directs the user to the process of registration or logging in.  

<ins>**Main Flow**:</ins>  
1. If the user is unauthenticated, the back-end applies access control policies and shows a list of acquisition options with limited descriptions.  
2. When the user clicks on an acquisition option to view more details, the system shows a message prompting the user to authenticate via manual registration or social login.  

***  

## UC 31-2: Support for Registration (with Email Validation)  
_Actor(s): Unregistered User, System, Keycloak_  

<ins>**Goal**:</ins>  
Automate the registration process with email validation and error handling for duplicate accounts or invalid data.  

<ins>**Preconditions**:</ins>  
\- UC 11-2: Unregistered User Registration, UC 11-3: Registered User Logging in.  
\- The Unregistered user chooses to register, login, or purchase, pushing the appropriate button.  
\- The user is unauthenticated (not registered into the platform).  
\- The system is integrated with Keycloak for authentication and access control.  
\- Keycloak is configured to offer both manual registration and social login (SSO) options.  

<ins>**Postconditions**:</ins>  
\- The user’s email address is validated successfully.  
\- Alternatively, SSO identification is validated successfully.  
\- Errors during registration (e.g., duplicate accounts, invalid email format) are handled, and the user is notified with clear messages.  
\- After successful registration, the back-end provides access to the full, detailed list of acquisition options.  

<ins>**Main Flow**:</ins>  
1. The unregistered user navigates to the system's login page.  
2. The user chooses manual registration or registration through social login (SSO).  
3. Keycloak verifies email (manual registration) or receives email from the identity provider (SSO).  
4. An account is automatically created in Keycloak.  
5. The user can log in with email and password OR through SSO.  
6. The authenticated user can now view detailed acquisition data.  

***  

## UC 31-3: Support with Keycloak for Logging in of Registered User  
_Actor(s): User, System, Keycloak_  

<ins>**Goal**:</ins>  
Authenticate a registered user through a Keycloak mechanism and grant access to their accounts and interact with the platform's features, such as viewing more details of acquisition options.  

<ins>**Preconditions**:</ins>  
\- UC 11-2: Unregistered User Registration, UC 11-3: Registered User Logging in.  
\- The Registered user chooses to register, login, or purchase, pushing the appropriate button.  
\- The user is registered but not logged into the platform.  
\- The system is integrated with Keycloak for authentication and access control.  
\- Keycloak is configured to offer either manual or social login (SSO) options.  

<ins>**Postconditions**:</ins>  
\- After successful authentication, the back-end provides access to the full, detailed list of acquisition options.  

<ins>**Main Flow**:</ins>  
1. The registered user navigates to the system's login page.  
2. The user chooses manual or social login (SSO).  
3. The authenticated user can now view detailed acquisition data.  

***  
## UC 31-4: Support of Account Updates through Back-office  
_Actor(s): Registered User, System, Keycloak, BM_  

<ins>**Goal**:</ins>  
Allow back-office managers (BM - MVP1) to update user account information (Note: registered users can do that in MVP2).  

<ins>**Preconditions**:</ins>  
\- UC 31-2: Support with Keycloak of Registration or Logging in.  
\- UC 41-1: Manual support of account updates.  

<ins>**Postconditions**:</ins>  
\- The user’s updated account information is validated and saved successfully.  
\- After a successful user account update, the back-end provides data to the front end.  

<ins>**Main Flow**:</ins>  
1. The BM navigates to the user's account settings in the back-office (BO).  
2. Keycloak enables the BM to modify details (e.g., name, address, email) and validates the inputs in real-time.  
3. Keycloak saves the changes upon successful validation.  
4. The system updates data in the User’s Self-Service (FrontEnd).