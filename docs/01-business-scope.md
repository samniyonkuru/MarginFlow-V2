# MarginFlow V2 - Business Scope

## 1. Business Problem

Companies need to estimate production costs and expected margin when submitting prices to potential customers. These prices needs to incur for expected productivity level and material costs. When calculations are performe using separate tools or spreadsheets maintaining a consistent calculation methodology can become difficult.

## 2. Objective

Allow companies to calculate their expected production costs and margins for given selling prices, based on theoretical productivity levels and specified material costs.

## 3. MVP Scope

- Import quotation inputs from an Excel file
- Record machine parameters
- Receive material specifications and material prices as quotation inputs
- Calculate expected production costs based on machine parameters and quotation inputs
- Calculate expected margin for a given selling price
- Calculate a target selling price for a given expected margin
- Record quotation history

## 4. Out of scope

- ERP integration
- User authentication
- Multi-company / multi-site management
- Approval workflows
- Power BI integration
- Excel export
- Actual vs quotation comparison
- SaaS subscription management
- Advanced user permissions
- Production scheduling

## 5. Main Business Process

1. Define machine parameters
2. Define costing rules and parameters required for production simulation
3. Download the quotation input template
4. Fill in the input template, including material specifications, quotation-specific costs, and either a target selling price or a target margin
5. Create a quotation by uploading the completed input template
6. Calculate:
   - material consumption costs
   - productivity-driven production costs
   - additional quotation costs
7. Calculate either the expected margin or the required selling price
8. Save the quotation automatically
9. Review quotation history

### 5.1 Costing Logic

#### Productivity-Driven Costs

- Direct labor cost
- Energy cost
- Fixed cost

These costs are calculated by multiplying the hourly cost rate by the expected production time.

#### Material-Consumption Costs

- Printed material cost
- Ink cost
- Adhesive cost
- Wax cost

These costs are calculated by multiplying the expected consumption in kilograms by the corresponding cost per kilogram.

#### Additional Quotation Costs

- Delivery cost
- Storage cost
- Packing cost

Delivery cost is calculated by multiplying the number of pallets per delivery by the number of deliveries and the delivery price per pallet.

Delivery Cost =
Number of Pallets per Delivery
× Number of Deliveries
× Delivery Price per Pallet

Storage cost is calculated by multiplying the number of pallets by the weekly storage cost per pallet and the expected storage duration in weeks.

Packing cost is calculated by multiplying the number of pallets by the packing cost per pallet.

### 5.2 Production and Consumption Logic

#### Production Time

Production time consists of setup time and running time.

Production Time = Setup Time + Running Time

##### Setup Time

Setup time consists of:

- A fixed setup time
- An additional setup time for each printing material

Setup Time =
Fixed Setup Time
+ (Number of Printing Materials × Setup Time per Printing Material)

##### Running Time

Running time is calculated based on the total number of linear meters to process and the machine running speed.

Running Time (minutes) = Linear Meters to Process / Machine Speed (meters per minute)

##### Linear Meters to Process

The linear meters to process are derived from the required quotation quantity provided in the input file.

The quotation quantity is first converted into the corresponding machine linear meters.

Setup waste and running waste are then added for each production process to determine the required linear meters to process at each production stage.

##### Waste Calculation

For each production process, the required linear meters include:

- Setup waste
- Running waste

Setup waste is a fixed quantity of linear meters added for each setup.

Running waste is calculated as a percentage of the linear meters processed.

For the printing process, setup-related requirements also depend on the number of printing materials.

##### Printing Setup Waste

For the printing process, setup waste consists of:

- A fixed setup waste
- An additional setup waste for each printing material

Printing Setup Waste =
Fixed Setup Waste
+ (Number of Printing Materials × Setup Waste per Printing Material)

##### Running Waste

Running waste is calculated by applying a fixed waste percentage defined for each production process.

Running Waste =
Linear Meters to Process × Running Waste Percentage

#### Material consumption

##### Printed Material

For each printed material provided in the input file, the grammage in grams per square meter (g/m²) must be specified.

The required surface area is calculated using the linear meters required for the first production process and the machine width.

Required Surface (m²) =
Linear Meters to Process × Machine Width (m)

The required weight of each printed material is then calculated by multiplying the required surface area by the material grammage and converting grams into kilograms.

Printed Material Consumption (kg) =
Required Surface (m²) × Grammage (g/m²) / 1,000

##### Printing Component Consumption

Printing component consumption is calculated based on the dry deposition at 100% coverage and the expected coverage percentage.

This calculation applies to all printing components, including:
- Ink
- Adhesive
- Wax

Dry Component Deposition =
Dry Deposition at 100% Coverage × Coverage Percentage

Component Consumption (kg) =
Required Surface (m²) × Dry Component Deposition (g/m²) / 1,000

Component Cost =
Component Consumption (kg) × Dry Component Price (€/kg)

## 6. Business Objects

### Machine

Purpose:
The machine provides the parameters required to calculate the linear meters and square meters to process, production time, waste, and production costs.

Main information:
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

### Quotation

Purpose:
The quotation represents the simulation of the production processes based on the quotation inputs and the defined machine parameters.

Main information:
- Required quantity
- Selling price or target margin
- Production cost
- Material consumption
- Production time
- Calculated margin or required selling price

### Production process

Purpose:
The production processes are the step required to produce the simulated production

Main information:
- Process type
- Machine involved
- Process sequence
- Linear meters to process
- Square meters to process
- Production time
- Setup waste
- Running waste

### Printed Material

Purpose:
A printed material represents a material required to produce the simulated product.

Input information:
- Material name / type
- Price per kilogram
- Grammage per square meter
- Thickness in microns

Calculated information:
- Required surface
- Material consumption
- Material cost

### Printing Component

Purpose:
A printing component represents a consumable used during a production process, such as ink, adhesive, or wax.

Input information:
- Component type
- Dry deposition at 100% coverage
- Coverage percentage
- Price per kilogram of dry component

Calculated information:
- Dry deposition based on coverage
- Component consumption
- Component cost

### Delivery

Purpose:
Calculate the delivery cost based on the delivery destination and delivery requirements.

Input information:
- Delivery destination
- Number of pallets per delivery
- Number of deliveries
- Delivery price per pallet

Calculated information:
- Total delivery cost

### Storage

Purpose:
Calculate the storage cost based on the number of pallets stored over time and the planned delivery schedule.

Input information:
- Initial number of pallets to store
- Number of deliveries
- Pallets delivered per delivery
- Time between deliveries
- Storage price per pallet per week

Calculated information:
- Pallets stored over time
- Total pallet-weeks
- Total storage cost

### Packing

Purpose:
Calculate the packing cost based on the number of pallets.

Input information:
- Number of pallets
- Packing cost per pallet

Calculated information:
- Total packing cost

# 7. Business Object relaions

Quotation
    │
    |-- has 1..n -> Production Processes
    │                 │
    │                 |-- uses 1 -> Machine
    │
    |-- has 1..n -> Printed Materials
    |-- has 0..n -> Printing Components
    |-- has 0..n -> Delivery
    |-- has 0..n -> Storage
    |-- has 0..n -> Packing

# 8. Business Rules

### BR-001 - Quotation Target

A quotation must specify either:
- a selling price, or
- a target margin.

Both cannot be used as calculation targets at the same time.

### BR-002 - Production Processes

A quotation must contain at least one production process.

Each production process must use exactly one machine.

### BR-003 - Printed Materials

A quotation must contain at least one printed material.

Each printed material must specify:
- price per kilogram
- grammage per square meter

### BR-004 - Machine Parameters

A machine must contain the parameters required to calculate production time, waste and production costs.

### BR-005 - Cost Calculation

The expected production cost is the sum of:
- productivity-driven costs
- material-consumption costs
- additional quotation costs

### BR-006 - Costs Cannot Be Negative

Each individual cost must be greater than or equal to zero.

# 9. Use cases

### UC-001 - Manage Machine Parameters

Actor:
User

Goal:
Create and maintain the machine parameters required for production simulation.

Main actions:
- Create a machine
- Update machine parameters
- Review existing machines

### UC-002 - Download Quotation Template

Actor:
User

Goal:
Download the Excel template required to create a quotation.

Main actions:
- Download the latest quotation input template

### UC-003 - Create Quotation

Actor:
User

Goal:
Create a quotation by uploading a completed input template.

Main actions:
- Upload the Excel input file
- Validate the quotation inputs
- Create the quotation

### UC-004 - Calculate Quotation

Actor:
User

Goal:
Calculate the expected production cost and pricing result.

Main actions:
- Determine the required production processes
- Apply machine parameters
- Calculate production time and waste
- Calculate material consumption
- Calculate productivity-driven costs
- Calculate material-consumption costs
- Calculate additional quotation costs
- Calculate either expected margin or required selling price

### UC-005 - Review Quotation History

Actor:
User

Goal:
Review previously calculated quotations.

Main actions:
- View quotation history
- Open a quotation
- Review its inputs and calculated results