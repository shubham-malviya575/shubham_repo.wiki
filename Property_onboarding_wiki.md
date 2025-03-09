# Property Onboarding & Metadata  

## Property Metadata in Back Office  
*(uploaded manually by Back Office Manager)*  

### Basic Information  
- **Property ID**: System-generated unique identifier  
- **Property Name**: Short, clear name (e.g., "Luxury Apartment in Downtown")  
- **Property Type**: Residential, Commercial, Mixed-use, Industrial, Vacation Rental, Holiday Rental  
- **Intended Use**: Rental Income, Flipping, Short-Term Rental, Long-Term Investment  
- **Property Status**: Available, Under Maintenance, Under Review, Rented  
- **Listing Date**: When the property was added to the system  
- **Sale Date**: When the property was sold  

### Location Details  
- **Street Address**:   
- **City**: Where the property is located  
- **State/Province**:   
- **Country**:   
- **Latitude**: For mapping (e.g., 34.052235)  
- **Longitude**: For mapping (e.g., -118.243683)  

### Financial Details  
*(not a final version, pending inputs from Karim & Alexandra)*  
- **Property Valuation / Current Value / Market Price**: System-calculated or manually updated or based on appraisal reports  
- **Expected Market Price**:   
- **Year of Expected Market Price**:   
- **Data Related to Ownership of Shares**:   
- **Data Related to Previous Earnings**:   
- **Data Related to Expected Earnings**:   

### Asset Sharing (Tokenization) Details  
- **Initial Market Price**: The base valuation of the property, used to determine share pricing  
- **Maximum Token Supply**: Total tokens representing this property (e.g., 100,000)  
- **Initial Token Price**: Value per token  
- **Currency**: Used for valuation and transactions  
- **Stage-Based Pricing**: A dynamic pricing model where share prices adjust at different project stages, if applicable  
- **Sale Price for Distribution**: The final price per share after deducting platform fees  

### Physical & Structural Information  
- **Total Area**: Property size in square feet/meters (e.g., 2500.5)  
- **Number of Bedrooms**: Total bedrooms in the property (e.g., 4)  
- **Number of Bathrooms**: Total bathrooms in the property  
- **Studio**: Yes/No (Indicates whether the property is a studio apartment)  
- **Number of Units/Floors**: Total units or floors within the property (if applicable)  
- **Floor Number**: The specific floor on which the property is located (e.g., 6)  
- **Total Floors in Building**: The total number of floors in the building (e.g., 9)  
- **Construction Year**: Year built or expected completion date  
- **Amenities & Features**: List of included facilities (e.g., Balcony, Private Garden, Fireplace, etc.)  
- **Property Description**: Appendix including details like Gated Community, Smart Lock, Furnishing status, Utilities, Internet & Cable TV Providers, Kids' Play Area, etc.  

### Media & Additional Information  
- **Property Images**: Uploaded photos  
- **Virtual Tour / 3D Model**: If available  
- **Floor Plan / Architectural Drawings**:   

### System Information  
- **Active Status**: Whether the property is currently active in the system  
- **Created Timestamp**: System-generated date/time of property onboarding  
- **Last Updated Timestamp**: Most recent modification date/time  

---  

## Property Onboarding, Tokenization & Listing   

### Overall Process Flow  
1. Property is uploaded to Back Office →  
2. Property is tokenized (Shares are issued) →  
3. Shares are allocated to buyers →  
4. Shares can be traded in the Secondary Market.  

### Back-Office/BackEnd Processes  

#### Step 1: Property Onboarding  
- The Back Office Manager (BM) adds a new property entry in the Back Office (BO).  
- The BO Manager fills in all relevant metadata fields (e.g., property details, valuation, compliance, ownership).  
- The BO Manager defines Asset Sharing (Tokenization) parameters:  
  - Initial Market Price  
  - Maximum Token Supply  
  - Initial Token Price  
  - Currency   
  - Stage-Based Pricing (if applicable)  

#### Step 2: Validation Process  
- Property details go through a 4-eye validation process (internal review).  
- The BM submits the property for validation.  
- Once validated, the BO Manager publishes the property for purchase.  

#### Step 3: Syncing with Core & Tokenization  
- The property status in BO updates to "Available for Investment".  
- The BO syncs the property data to the Core and Core registers asset in Ledger.  
- The Core processes the property valuation and divides it into shares.  
- The Core updates the Ledger with:  
  - Property ID  
  - Number of shares issued  
  - Initial Share Price  
  - Timestamp of issuance  
- The Core syncs property data back to the Back Office & Frontend.  

#### Step 4: Share Allocation  
- Buyers purchase shares via the platform’s Frontend.  
- The Frontend records buyer transactions and sends data to the Core.  
- The Core updates the BO with new ownership records.  

### Frontend Process  

#### Step 1: Listing on Marketplace  
- Once listed, the property appears in the Marketplace on the Frontend.  
- Buyers can see a summary of property details.  

#### Step 2: Buyer Interaction & Share Purchase  
- Buyers select a property and purchase shares.  
- The Frontend pushes buyer transaction data to the Core.  
- The Core updates buyer records and syncs with the Back Office.  

---  

## Rules & Access Control  

### Buyers  
- **Access**: Summary, financials, and images.  
- **MVP1**: No restrictions on visibility or purchasing.  

### Back Office Managers  
- **Access**: Full property data (ownership, compliance, metadata).  
- **Permissions**:  
  - Manage property listings  
  - Validate & approve property onboarding  
  - Adjust tokenization parameters  
  - Remove properties from listing (MVP2)  