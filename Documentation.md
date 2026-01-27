# Outlook Multi-Agent System

## Overview

The Outlook Multi-Agent System is a Python application designed to automate email processing using a multi-agent system. It leverages the CrewAI framework to create and manage agents that classify, summarize, detect urgency, analyze tone, and generate responses for emails.

## Features

- **Email Classification**: Categorizes emails into different types.
- **Content Summarization**: Provides concise summaries of email content.
- **Urgency Detection**: Identifies urgent emails.
- **Tone Analysis**: Analyzes the tone of emails.
- **Response Generation**: Generates appropriate responses to emails.

## Installation

### Prerequisites

- Python 3.8 or higher
- Outlook installed on the system
- Ollama installed and configured

### Steps

1. Clone the repository:
    ```sh
    git clone https://github.com/yourusername/outlook-multi-agent-system.git
    cd outlook-multi-agent-system
    ```

2. Install the required dependencies:
    ```sh
    pip install -r requirements.txt
    ```

3. Ensure Ollama is installed and running:
    ```sh
    python src/utils/ollama_installer.py
    ```

4. Configure the system by editing the `src/config/config.py` file:
    ```python
    POLLING_INTERVAL = 300  # Interval in seconds to check for new emails
    MODEL_NAME = "phi3.5:3.8b-mini-instruct-q4_K_M"  # Model name for the LLM
    USER_IDENTITY = "Mario DE WEERD"  # User identity for the system
    ```

5. Run the application:
    ```sh
    python src/main.py
    ```

## Configuration

### Agents

The system uses several agents defined in `src/crew.py`:

- **Email Classifier**: Classifies emails into different categories.
- **Summarizer**: Summarizes the content of emails.
- **Urgency Detector**: Detects urgent emails.
- **Tone Analyzer**: Analyzes the tone of emails.
- **Draft Creator**: Generates responses to emails.

### Tasks

Each agent is associated with specific tasks:

- **Classify Email**: Task for the Email Classifier agent.
- **Summarize Content**: Task for the Summarizer agent.
- **Detect Urgency**: Task for the Urgency Detector agent.
- **Analyze Tone**: Task for the Tone Analyzer agent.
- **Generate Response**: Task for the Draft Creator agent.

## Usage

1. **Run the Application**:
    ```sh
    python src/main.py
    ```

2. **Monitor Logs**:
    The application logs its activities to the console. Ensure to monitor the logs for any issues or important information.

3. **Customization**:
    - **Agents**: Modify the agents in `src/crew.py` to change their behavior or add new agents.
    - **Tasks**: Update the tasks in `src/crew.py` to change the tasks associated with each agent.
    - **Configuration**: Adjust the configuration in `src/config/config.py` to change the polling interval, model name, or user identity.

## Contributing

Contributions are welcome! Please follow these steps to contribute:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and commit them with descriptive messages.
4. Push your changes to your fork.
5. Create a pull request to the main repository.

## License

This project is licensed under the MIT License. See the `LICENSE` file for more details.
