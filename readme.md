# Google ADK Time-Telling Agent 🚀

This repository contains a simple but powerful agent built with Google's Agent Development Kit (ADK). The project was started by following the official [ADK Python getting started guide](https://google.github.io/adk-docs/get-started/python/) and was then extended to tell the **real-time current time** in various cities using a custom, functional tool.

---

## Demo

Here is the agent successfully using its custom `get_current_time` tool to fetch the live time in London.



---

## What I Learned

This project served as a hands-on introduction to building AI agents. Key skills and concepts I learned include:

* **ADK Fundamentals:** Setting up the development environment and scaffolding a new agent.
* **Google Cloud Authentication:** Authenticating a local application with Google Cloud services using Application Default Credentials (`gcloud auth application-default login`).
* **Tool Creation:** Understanding the difference between a simple **mock tool** and building a **functional tool** that connects to external libraries (`pytz`) to fetch live data.
* **Debugging Tool-Use:** Troubleshooting why an agent fails to call its tool, including common mistakes like unsaved files or missing dependencies.
* **Agent Configuration:** Learning the specific roles of the `instruction` (the agent's persona and rules) and `description` (metadata for other systems) parameters.

---

## Key Features

* **Core Agent:** Built with the `google-adk` library and powered by the Gemini model.
* **Real-Time Tool:** Features a custom `get_current_time` tool that uses the `pytz` library to accurately fetch the current time for cities across different timezones.
* **Intelligent Tool-Use:** The agent correctly understands user requests and decides when to call its time-telling tool versus answering a general knowledge question.

---

## How to Run This Project

### Prerequisites

* Python 3.9+
* Git
* [Google Cloud SDK](https://cloud.google.com/sdk/docs/install) installed and configured.

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd <your-repo-name>
```

### 2. Set Up the Environment

This will create an isolated virtual environment and install the required Python libraries.

```bash
# Create and activate the virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Authenticate with Google Cloud

This command allows your local agent to securely call Google's APIs. A browser window will open for you to log in.

```bash
gcloud auth application-default login
```

### 4. Run the Agent

You can interact with the agent through the command line or the web interface.

```bash
# To run in your terminal
adk run cloud_agent

# OR, to run the web interface
adk web
```

---

## 💡 Common Troubleshooting

Based on my experience building this, here are solutions to a couple of common issues:

* **Problem:** The agent gives a generic, wrong, or mock answer (e.g., "10:30 AM") for the time.
    * **Solution:** You likely forgot to **save the `agent.py` file** after adding the real code, or you need to **restart the `adk web` server** to load the changes.

* **Problem:** The program crashes with `ModuleNotFoundError: No module named 'pytz'`.
    * **Solution:** The required libraries were not installed in your virtual environment. Make sure your venv is active and run `pip install -r requirements.txt`.