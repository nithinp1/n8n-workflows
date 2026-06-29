# n8n-workflows

This repository contains simple n8n workflow examples that you can import into an n8n instance.

## Workflows

- Simple Agent
  - A chat-based AI agent workflow that uses Ollama and a Jina AI tool.
  - Useful for testing a conversational agent with memory and web content reading.

- YouTube Auto Upload Workflow
  - A workflow that downloads videos from Google Drive, analyzes them with Gemini, generates a title and description, and uploads them to YouTube.
  - It also sends a Telegram message after a successful upload.

## How to use

1. Open your n8n instance.
2. Copy the entire workflow file.
3. Create a new workflow in n8n and paste the content.
4. If nothing appears right away, wait a moment and try again.
5. If pasting does not work, import the workflow JSON file from the workflows folder instead.

### Alternative import method

1. Open your n8n instance.
2. Import the workflow JSON files from the workflows folder.
3. Update any credentials or IDs used by the nodes.
4. Activate the workflow and run it.

## Files

- workflows/simple-agent.json
- workflows/Youtube-auto-upload-workflow.json