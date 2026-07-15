# Product Dataset Automation with n8n

An end-to-end automation that receives a product CSV dataset, processes
product performance metrics, updates Google Sheets, and provides data
for a Looker Studio dashboard.

## Video Demonstration

Click the thumbnail below to watch the complete workflow:

[![Watch the Product Dataset Automation Demo](youtube-thumbnail.png)](https://youtu.be/IbtIZwdu5yQ?si=GRM7vAF4ZsnZ6U9X)

## Workflow Overview

```text
CSV Dataset Upload
        ↓
n8n Webhook
        ↓
Extract CSV Data
        ↓
Create Products Array
        ↓
Analyze Product Data
        ↓
Update Google Sheets
        ↓
Looker Studio Dashboard
```

## Features

- Receives CSV files through an n8n webhook
- Extracts and validates product records
- Calculates revenue, cost and gross profit
- Calculates gross margin and average selling price
- Identifies low-stock products
- Identifies low-margin products
- Identifies products with high return rates
- Generates monthly performance trends
- Updates Google Sheets automatically
- Returns dashboard-ready JSON data
- Supports Looker Studio reporting

## Technologies Used

- n8n
- JavaScript
- CSV
- Webhooks
- Google Sheets
- Looker Studio

## Download the Workflow

Download this file from the repository:

```text
product-analysis-public-template.json
```

## Installation

1. Download `product-analysis-public-template.json`.
2. Open your n8n account.
3. Create a new workflow.
4. Import the JSON file.
5. Open the `Save Product Details` node.
6. Connect your own Google Sheets account.
7. Select your own spreadsheet and `product_detail` sheet.
8. Open the `Save Monthly Trend` node.
9. Select the same spreadsheet and `monthly_trend` sheet.
10. Open the Webhook node and copy your webhook URL.
11. Test the workflow with your CSV dataset.
12. Activate the workflow after testing successfully.

## Supported CSV Fields

```text
product_id
product_name
category
date
quantity
revenue
cost
inventory
rating
returns
reorder_point
```

The workflow also supports alternative field names such as:

```text
productId
sku
units_sold
sales
cogs
stock
returned_units
order_date
```

## Google Sheets Requirements

Create one Google spreadsheet with two sheets:

```text
product_detail
monthly_trend
```

After importing the workflow, select your own Google Sheets credentials
and spreadsheet in both Google Sheets nodes.

## Security

The public workflow does not contain:

- API keys
- Google credentials
- OAuth tokens
- Private spreadsheet IDs
- Personal computer paths
- Production webhook domains
- Customer information

Users must connect their own credentials after importing the workflow.

## Author

Created as an end-to-end product analysis and dashboard automation project.

## Demo

Watch the full demonstration on YouTube:

[Product Dataset Automation — Full Workflow](https://youtu.be/IbtIZwdu5yQ?si=GRM7vAF4ZsnZ6U9X)
