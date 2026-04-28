# Energy Shield Windows & Doors - AI Voice Agent & Booking Automation

<p align="center">
  <strong>An intelligent n8n workflow architecture for handling voice AI interactions, RAG-based knowledge retrieval, and automated Airtable appointment bookings.</strong>
</p>

<p align="center">
  <img alt="n8n" src="https://img.shields.io/badge/n8n-FF6C37?logo=n8n&logoColor=white">
  <img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white">
  <img alt="Airtable" src="https://img.shields.io/badge/Airtable-18BFFF?logo=airtable&logoColor=white">
</p>

---

## 📖 Overview

This repository contains two integrated **n8n workflows** designed to power "Sarah", an AI-driven Voice Agent for Energy Shield Windows & Doors in Arizona. The system handles inbound voice interactions, intelligently answers FAQs using a Supabase vector knowledge base, extracts structured lead information, and autonomously books verified appointments into Airtable.

---

## 🏗️ Architecture & Workflows

The solution is divided into two primary n8n workflows:

### 1. Energy Shield - RAG Query (`Energy Shield - RAG Query (1).json`)
This workflow acts as the conversational brain of the voice agent.
- **Webhook Integration**: Receives transcription and interaction data from the voice agent provider (e.g., ElevenLabs).
- **LangChain AI Agent**: Utilizes `gpt-4o-mini` with a strict two-mode system prompt:
  - **Mode 1 (Conversation)**: Handles general FAQs, utilizing a `knowledge_query` tool connected to a **Supabase Vector Store** to retrieve context on windows, doors, warranties, and energy efficiency.
  - **Mode 2 (Booking Trigger)**: Activates when the user confirms their booking details.
- **Data Extraction**: Extracts Name, Phone, Address, City (validated against specific Arizona areas), Service Type, and Time Slot using JS heuristics.
- **Forwarding**: Triggers the Booking Handler workflow via a secure HTTP POST request once all details are gathered.

### 2. Energy Shield - Booking Handler (`Energy Shield - Booking Handler.json`)
This workflow acts as the backend processor and CRM integrator.
- **Payload Reception**: Receives the structured JSON payload from the RAG Query workflow.
- **Advanced Data Healing & Validation**:
  - **Date Normalization**: Self-heals date formats without unexpected timezone shifts.
  - **City Mapping**: Normalizes Phoenix-area city names.
  - **Phone Cleaning**: Strips non-numeric characters and validates 10-digit formats.
  - **Service Classification**: Categorizes input strictly into "Windows", "Doors", or "Both".
  - **Time Slot Resolution**: Uses fuzzy matching to map conversational times (e.g., "around 2pm") into strict "Morning 9-12" or "Afternoon 12-5" slots.
- **Airtable Integration**: Creates a new record in the Energy Shield Airtable base with the status "New".
- **Response**: Sends a formatted JSON success/error response back down the chain.

---

## ⚙️ Setup & Installation

To deploy these workflows to your own n8n instance:

1. **Import Workflows**:
   - Open your n8n workspace.
   - Go to **Workflows** > **Add Workflow**.
   - Select **Import from File** and upload the `.json` files from this repository.

2. **Configure Credentials**:
   You will need to set up the following credentials in your n8n environment:
   - **OpenAI API Key**: For the LangChain Chat Model and Embeddings.
   - **Supabase API / Database credentials**: For the Vector Store knowledge base (`site_knowledge`).
   - **Airtable Personal Access Token**: To allow the Booking Handler to create records.

3. **Update Webhook URLs**:
   - In the **RAG Query** workflow, update the `HTTP Request` node to point to the production webhook URL of your deployed **Booking Handler** workflow.
   - Connect your Voice AI provider (e.g., ElevenLabs, Vapi) to the production webhook URL of the **RAG Query** workflow.

---

## 🔒 Logic & Constraints

The AI is heavily constrained to ensure high-quality lead generation:
- **Service Area**: Hard-restricted to specific Arizona cities (Phoenix, Scottsdale, Tempe, etc.). The AI will politely decline users outside these zones.
- **Appointment Slots**: Limited strictly to `Morning 9-12` and `Afternoon 12-5`.
- **JSON Enforcement**: The LangChain agent strictly outputs structured JSON, preventing hallucinated or broken API calls.

---

## 📝 License

This project is proprietary. All rights reserved.
