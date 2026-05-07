# London Travel and Tours - n8n Workflow

This repository contains the automated n8n workflow for London Travel and Tours. The workflow is designed to automate customer interactions via WhatsApp, manage customer data and states using Google Sheets, and automatically process travel documents (such as passports) using LlamaIndex and Groq AI models.

## Repository Contents

* `london_travels_final.json`: The exported n8n workflow file. You can import this directly into your n8n instance.

## Required Integrations & Credentials

To run this workflow successfully, you will need to set up credentials for the following services within your n8n instance:

1. **Google Sheets**: For reading, appending, and updating customer information and case statuses.
2. **Twilio**: For sending and receiving WhatsApp messages to/from customers.
3. **LlamaIndex (Cloud)**: For extracting text/markdown from uploaded travel documents.
4. **Groq**: For running LLM queries to extract specific data (e.g., passport numbers) from the parsed document text.

## Setup Instructions

1. Clone this repository to your local machine.
2. Open your n8n instance.
3. Go to **Workflows** -> **Import from File...** and select `london_travels_final.json`.
4. Once imported, you will see warnings on nodes that require credentials. Click on each and configure your API keys or OAuth settings.
5. Save and activate the workflow.

## Security

* **Never commit API keys or secrets to GitHub.**
* A `.gitignore` file has been included to ensure that local `.env` files are not pushed to the repository.
* You can use the provided `.env.example` as a template for your local environment configuration.
