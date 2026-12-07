# ⚖️ FIR Summarizer Workflow

An automated [n8n](https://n8n.io/) workflow designed to process legal incident reports, summarize the events, extract key entities, and output a structured judicial brief as a Markdown file.

## 📌 Overview

This workflow leverages Large Language Models (LLMs) via the **Google Gemini 3.6 Flash** model to analyze a raw First Information Report (FIR) or incident text. It automatically extracts key legal details and saves a structured summary directly to your local file system.

```mermaid
graph TD
    Trigger([Manual Trigger]) --> InputNode[Edit Fields<br/><i>Defines Input text</i>]
    InputNode --> LLMChain[Basic LLM Chain<br/><i>Judicial Assistant Prompt</i>]
    Gemini[Google Gemini Chat Model<br/><code>models/gemini-3.6-flash</code>] -.->|API Connection| LLMChain
    LLMChain --> MapResult[Edit Fields 1<br/><i>Map output to final_document</i>]
    MapResult --> Convert[Convert to File<br/><i>Generate Markdown binary</i>]
    Convert --> WriteDisk[Read/Write Files from Disk<br/><i>Save to Downloads/FIR_Brief.md</i>]

    classDef default fill:#1E293B,stroke:#38BDF8,stroke-width:1px,color:#F8FAFC;
    classDef trigger fill:#0F766E,stroke:#14B8A6,stroke-width:1px,color:#F8FAFC;
    classDef model fill:#6B21A8,stroke:#A855F7,stroke-width:1px,color:#F8FAFC;
    class Trigger trigger;
    class Gemini model;
```

---

## 🛠️ How It Works

1. **Trigger:** The workflow starts via a manual execution trigger inside n8n.
2. **Input Preparation:** The **Edit Fields** node contains a variable `document_text` representing the raw incident or FIR description.
3. **AI Processing:** The text is passed into a **Basic LLM Chain** powered by **Google Gemini 3.6 Flash**. Using a tailored system instruction:
   > *"You are a judicial assistant. Summarize the following incident report, extract the key entities, and format it as a short brief."*
4. **Output Extraction:** The model's response is mapped to `final_document`.
5. **File Conversion:** The text is converted into a binary Markdown file format with a timestamped metadata pattern: `FIR_Brief_YYYY-MM-DD.md`.
6. **Local Storage:** The file is saved directly to the local Downloads folder at: `/home/ibrahim/Downloads/FIR_Brief.md` (configurable).

---

## 📋 Prerequisites

Before running the workflow, make sure you have:

1. **n8n Instance:** Installed and running (locally or on a server).
2. **Google Gemini API Key:** A valid API key from [Google AI Studio](https://aistudio.google.com/).
3. **n8n Local File System Access:**
   If running n8n in Docker, ensure the local directory path (e.g. `/home/ibrahim/Downloads/`) is mounted into the container, or that n8n's environment variables allow file system read/write:
   ```env
   N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true
   ```

---

## 🚀 Getting Started

### 1. Import the Workflow
1. Copy the contents of the [fir-summarizer-workflow.json](file:///home/ibrahim/Development/projects/Automation/n8n/FIR%20Summarizer/fir-summarizer-workflow.json) file.
2. Open your n8n dashboard.
3. Create a new workflow, then press `Ctrl + V` (or `Cmd + V` on macOS) to paste the nodes directly into the canvas.

### 2. Configure Credentials
1. Click on the **Google Gemini Chat Model** node.
2. Add a new credential under **Google Gemini(PaLM) API account**.
3. Paste your Gemini API key and save it.

### 3. Adjust File Output Path
1. Open the **Read/Write Files from Disk** node.
2. Change the output file path `/home/ibrahim/Downloads/FIR_Brief.md` to a valid location on your local machine or server.

### 4. Execute and Test
1. Click **Execute Workflow** at the bottom of the editor.
2. Check your configured output path to find the newly generated `FIR_Brief.md` file.

---

## 🔧 Customization Options

* **Automate the Input:** Instead of using the manual trigger and static `document_text`, you can replace the **Manual Trigger** node with an **Email Trigger**, a **Webhook**, or a **Google Drive Trigger** to capture FIR documents automatically.
* **Refine the AI Prompt:** Modify the prompt inside the **Basic LLM Chain** node to change the structure of the judicial summary (e.g., extracting specific fields like *Date of Incident*, *Suspect Details*, *Items Stolen*, or *Applicable Legal Code*).
* **Change LLM Model:** The workflow uses `models/gemini-3.6-flash`, but you can easily swap it for a larger model like `gemini-1.5-pro` or others depending on your quality and latency needs.
