# Email Template Variables Documentation

## Overview
The email template system allows you to create reusable email templates with dynamic variables that are automatically replaced with actual data when sending emails to partners.

---

## Available Template Variables

### Partner Information
- `{partner.name}` - Partner company name
- `{partner.email}` - Partner contact email
- `{partner.phone}` - Partner phone number
- `{partner.website}` - Partner website URL
- `{partner.contact}` - Partner contact person name

### Service Information

**General Service Variables:**
- `{service.types}` - All requested service types (comma-separated)
- `{service.count}` - Total number of services requested
- `{service.route}` - Full route (e.g., "USA → Germany")
- `{service.origin}` - Origin country
- `{service.destination}` - Destination country

**Individual Service Variables (for multiple services):**
- `{service.type1}` - First service type
- `{service.type2}` - Second service type
- `{service.type3}` - Third service type
- ... (continues for each service selected)

### Shipment Details

**General Shipment Variables:**
- `{shipment.weight}` - Weight of first item (e.g., "500 kg")
- `{shipment.dimensions}` - Dimensions of first item (e.g., "100 x 80 x 60 cm")
- `{shipment.specifications}` - All physical specifications (multi-line if multiple items)
- `{shipment.itemCount}` - Total number of shipment items
- `{shipment.packageType}` - Package type (box, pallet, etc.)
- `{shipment.specialHandling}` - Special handling requirements (comma-separated)
- `{shipment.additionalNotes}` - Additional shipment notes

**Individual Item Variables (for multiple items):**
- `{shipment.item1.weight}` - Weight of item 1
- `{shipment.item1.dimensions}` - Dimensions of item 1
- `{shipment.item1.description}` - Description of item 1
- `{shipment.item1.details}` - Combined details of item 1
- `{shipment.item2.weight}` - Weight of item 2
- `{shipment.item2.dimensions}` - Dimensions of item 2
- `{shipment.item2.description}` - Description of item 2
- `{shipment.item2.details}` - Combined details of item 2
- ... (continues for each item added)

### Documentation Requirements
- `{docs.import}` - Import documentation required (Yes/No)
- `{docs.export}` - Export documentation required (Yes/No)

### Invoice Information
- `{invoice.attached}` - Invoice attachment status (Yes (attached)/No)
- `{invoice.value}` - Total invoice value
- `{invoice.currency}` - Invoice currency (USD, EUR, etc.)

### Request Details
- `{request.details}` - Additional details from customer request
- `{request.incoterms}` - Incoterms (comma-separated)

---

## How to Use Template Variables

### 1. In Email Templates (Email Templates Page)

Navigate to the Email Templates page and select a service type. Create your template using variables:

**Example Subject:**
```
Logistics Quote Request - {service.types} from {service.origin} to {service.destination}
```

**Example Body (All Services Combined):**
```
Dear {partner.name},

We are reaching out to request a quote for the following logistics services:

SERVICE DETAILS:
- Service Types: {service.types}
- Route: {service.route}
- Incoterms: {request.incoterms}

SHIPMENT SPECIFICATIONS:
{shipment.specifications}
- Package Type: {shipment.packageType}
- Special Handling: {shipment.specialHandling}

DOCUMENTATION:
- Import Documentation Required: {docs.import}
- Export Documentation Required: {docs.export}

INVOICE INFORMATION:
- Commercial Invoice: {invoice.attached}
- Total Value: {invoice.value} {invoice.currency}

ADDITIONAL DETAILS:
{request.details}

Please provide your best quote including:
1. Total cost breakdown
2. Transit time
3. Service inclusions/exclusions
4. Payment terms

We look forward to your response.

Best regards,
One Union Solutions
Contact: {partner.contact}
```

**Example Body (Individual Services):**
```
Dear {partner.name},

We require the following services for our shipment from {service.origin} to {service.destination}:

SERVICES REQUESTED ({service.count} services):
1. {service.type1}
2. {service.type2}
3. {service.type3}

SHIPMENT DETAILS:
Total Items: {shipment.itemCount}

Item 1:
- Weight: {shipment.item1.weight}
- Dimensions: {shipment.item1.dimensions}
- Description: {shipment.item1.description}

Item 2:
- Weight: {shipment.item2.weight}
- Dimensions: {shipment.item2.dimensions}
- Description: {shipment.item2.description}

Please provide separate quotes for each service if possible.

Best regards,
One Union Solutions
```

### 2. In Email Preview (Step 5)

When you reach Step 5 (Email Preview), the system will:
1. Automatically load the template for the first selected service type
2. Show all available variables in a collapsible panel
3. Allow you to edit the template before sending
4. Replace all variables with actual data for each partner

---

## Variable Replacement Logic

### Single Values
Most variables are replaced with a single value:
```
{partner.name} → "Global Logistics Inc"
{service.origin} → "USA"
```

### Multiple Values (Comma-Separated)
Some variables combine multiple values:
```
{service.types} → "IOR, Warehousing, Airfreight"
{shipment.specialHandling} → "Fragile, Temperature Controlled"
```

### Multi-Line Values
Shipment specifications can span multiple lines if there are multiple items:
```
{shipment.specifications} →
Item 1: Weight: 100 kg, Dimensions: 120 x 80 x 60 cm
Item 2: Weight: 50 kg, Dimensions: 80 x 60 x 40 cm
```

### Individual Service Access
When you have multiple services selected, you can access each one individually:
```
Total Services: {service.count}

Services Requested:
1. {service.type1}
2. {service.type2}
3. {service.type3}
```

Or use them in sentences:
```
We require {service.type1} and {service.type2} services for this shipment.
```

### Individual Item Access
When you have multiple shipment items, you can access each one individually:
```
Total Items: {shipment.itemCount}

Item 1:
- Weight: {shipment.item1.weight}
- Dimensions: {shipment.item1.dimensions}
- Description: {shipment.item1.description}

Item 2:
- Weight: {shipment.item2.weight}
- Dimensions: {shipment.item2.dimensions}
- Description: {shipment.item2.description}
```

### Default Values
If data is not provided, variables show default text:
```
{partner.phone} → "Not provided" (if no phone number)
{shipment.weight} → "Not specified" (if no weight)
{shipment.specialHandling} → "None" (if no special handling)
```

---

## Email Sending Process

### Step-by-Step Flow:

1. **Step 1-3**: Collect customer request, shipment details, and invoice information
2. **Step 4**: Select partners to contact
3. **Step 5**: Email Preview
   - System loads template for first service type
   - User can edit subject and message
   - User can add CC recipients
   - Variables are shown in helper panel
4. **Send**: System generates personalized email for each partner
   - Variables are replaced with actual data
   - Each partner gets customized email with their name, contact info, etc.

### Example Personalization:

**Template:**
```
Dear {partner.name},

We need {service.types} from {service.origin} to {service.destination}.
Weight: {shipment.weight}

Please contact us at your earliest convenience.
```

**Partner A receives:**
```
Dear Global Logistics Inc,

We need IOR, Warehousing from USA to Germany.
Weight: 500 kg

Please contact us at your earliest convenience.
```

**Partner B receives:**
```
Dear Fast Freight World,

We need IOR, Warehousing from USA to Germany.
Weight: 500 kg

Please contact us at your earliest convenience.
```

---
