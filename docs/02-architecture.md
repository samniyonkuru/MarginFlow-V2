# MarginFlow V2 - Architecture

## 1. Architecture Overview

MarginFlow will use a layered architecture composed of:

- Frontend
- API
- Domain
- Infrastructure
- Database

User
  |
  v
Frontend
  |
  v
API
  |
  v
Domain
  |
  v
Infrastructure
  |
  v
Database

## 2. Frontend

Purpose:
Provide the user interface and allow users to interact with MarginFlow.

Responsibilities:
- Display data
- Collect user inputs
- Upload quotation files
- Send requests to the API
- Display calculation results

Must not:
- Contain core business calculations
- Access the database directly

## 3. API

Purpose:
Expose MarginFlow functionalities to the frontend.

Responsibilities:
- Receive requests
- Validate request format
- Call the appropriate domain/application logic
- Return responses to the frontend

Must not:
- Contain complex business calculations
- Access the database directly

## 4. Domain

Purpose:
Contain the business rules and calculation logic of MarginFlow.

Responsibilities:
- Production time calculation
- Waste calculation
- Material consumption calculation
- Production cost calculation
- Margin calculation
- Business rule validation

Must not:
- Know about React
- Know about HTTP
- Know about SQL

## 5. Infrastructure

Purpose:
Handle communication with external systems and persistent storage.

Responsibilities:
- Read and write data
- Execute database queries
- Handle Excel file reading

## 6. Database

Purpose:
Persist the information required by MarginFlow.

Examples:
- Machine parameters
- Quotations
- Quotation results
- Production process result

## 6. Calculate Quotation Flow

1. User

   - Enter or update machine information
   - Download the quotation input template
   - Fill in the quotation input template
   - Upload the completed input file
   - Review the quotation result

2. Frontend

   - Display the machine parameter interface
   - Allow the user to download the quotation template
   - Allow the user to upload the completed input file
   - Send user requests to the API
   - Display the calculated quotation result

3. API

   - Receive machine parameter requests from the frontend
   - Receive the completed quotation input file
   - Request the required operations from the application/domain logic
   - Return the quotation result to the frontend

4. Domain

   - Validate the business inputs
   - Calculate required production quantities
   - Calculate production time and waste
   - Calculate material consumption
   - Calculate production and additional costs
   - Calculate the expected margin or required selling price
   - Return the quotation result

5. Infrastructure

   - Read the Excel input file and transform it into structured quotation data
   - Load machine parameters required for the calculation
   - Save machine parameters
   - Save the completed quotation and its calculated results
   - Communicate with the database

6. Database

   - Store machine parameters
   - Store quotation inputs required for quotation history
   - Store quotation calculation results

## 7. Calculate Quotation - Inputs and Outputs

### Inputs

The quotation calculation requires the following information.

#### Quotation Inputs

- Required quantity
- Quantity unit
- Product width
- Selling price or target margin
- Number of pallets
- Delivery requirements
- Storage requirements
- Packing requirements

#### Printed Materials

For each printed material:

- Material type
- Price per kilogram
- Grammage per square meter
- Thickness in microns

#### Printing Components

For each printing component:

- Component type
- Dry deposition at 100% coverage
- Coverage percentage
- Price per kilogram of dry component

#### Production Processes

For each required production process:

- Process type
- Process sequence
- Machine to use

#### Machine Parameters

The selected machine provides:

- Maximum width
- Running speed
- Fixed setup time
- Setup time per printing material
- Fixed setup waste
- Setup waste per printing material
- Running waste percentage
- Direct labor hourly cost
- Energy hourly cost
- Fixed hourly cost


### Outputs

The quotation calculation produces the following results.

#### Production Results

For each production process:

- Linear meters to process
- Square meters to process
- Setup waste
- Running waste
- Setup time
- Running time
- Total production time

#### Material Results

For each printed material:

- Required surface
- Material consumption in kilograms
- Material cost

For each printing component:

- Effective dry deposition
- Component consumption in kilograms
- Component cost

#### Additional Cost Results

- Delivery cost
- Storage cost
- Packing cost

#### Financial Results

- Productivity-driven cost
- Material-consumption cost
- Additional quotation cost
- Total production cost
- Selling price
- Margin value
- Margin percentage

## 8. Data Sources and Destinations

### Excel Input File

The Excel input file provides quotation-specific inputs such as:

- Required quantity
- Quantity unit
- Product width
- Selling price or target margin
- Printed material information
- Printing component information
- Delivery requirements
- Storage requirements
- Packing requirements
- Required production processes / machine selection

### MarginFlow Database

MarginFlow provides stored reference data such as:

- Machine parameters
- Historical quotations
- Historical quotation results

### Quotation Calculation Engine

The calculation engine combines:

- quotation-specific inputs from the Excel file
- stored machine parameters from MarginFlow

to produce the quotation calculation results.

### Application Output

The calculated results are stored in MarginFlow and displayed in the application.

Some results may also be exported to an output file for further analysis.

## 9. Application Model

### Quotation Input

Purpose:
Represent all quotation-specific information required by the calculation engine.

Contains:
- Required quantity
- Quantity unit
- Product width
- Selling price or target margin
- Printed materials
- Printing components
- Production processes
- Delivery requirements
- Storage requirements
- Packing requirements

### Machine

Purpose:
Represent the stored parameters of a production machine.

Contains:
- Machine identifier
- Machine name
- Maximum width
- Running speed
- Fixed setup time
- Setup time per printing material
- Fixed setup waste
- Setup waste per printing material
- Running waste percentage
- Direct labor hourly cost
- Energy hourly cost
- Fixed hourly cost

### Production Process Input

Purpose:
Represent a production step required for a quotation.

Contains:
- Process type
- Process sequence
- Machine identifier