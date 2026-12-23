# AI-Powered Customer Support Agent

An AI-powered customer support automation system built with **n8n, Google Gemini, and Google Sheets**.

## Project Overview

This project automates customer support for a fictional electronics store in Nigeria. It helps customers find product information, compare smartphones, receive personalised recommendations, and submit enquiries for human follow-up.

## Features

- **Product Lookup:** Retrieves product prices, brands, specifications, and stock availability.
- **Product Comparison:** Compares smartphones using inventory data.
- **Smart Recommendations:** Recommends products based on budget and specifications.
- **Alternative Suggestions:** Suggests available alternatives when a product is unavailable.
- **Customer Support:** Handles enquiries and refers unresolved issues to human support.
- **Customer Enquiry Logging:** Records voluntarily provided customer details and enquiries in Google Sheets.
- **Policy Handling:** Avoids inventing store policies when information is unavailable.

## Technologies Used

- n8n – Workflow automation
- Google Gemini – AI language model
- Google Sheets – Product inventory and customer enquiry database

## How It Works

1. A customer sends a message through the chat interface.
2. The AI agent interprets the request.
3. It retrieves relevant inventory information from Google Sheets when necessary.
4. Gemini generates a response based on the retrieved information.
5. Customer enquiries requiring follow-up can be recorded in a separate Google Sheet.

## Project Status

Working prototype. Core product lookup, comparison, recommendation, alternative suggestion, and customer enquiry logging features have been tested.

## Security

API keys, credentials, and customer information are not included in this repository.

## Future Improvements

- Improved error handling and recovery.
- Integration with a real human support channel.
- Order tracking and payment integration.
- Expanded store FAQ and policy database.
- Deployment and performance monitoring.


## Project Screenshots

### 1. n8n Workflow Overview
![Workflow Overview](workflow ai-agent.png)

### 2. Product Comparison Demo
![Product Comparison](demo chat.png)

### 3. Customer Enquiry Logging
![Customer Enquiry Logging](customer enquiry demo.png)

## Author

Chinedu Obioma Chidumebi
