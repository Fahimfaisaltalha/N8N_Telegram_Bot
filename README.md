# Build a Telegram Bot

An n8n workflow for a Telegram-based AI assistant that receives messages, processes them with Google Gemini, and sends a reply back to the same chat.

## Overview

This project demonstrates a practical Telegram automation built in n8n. The workflow captures incoming messages from Telegram, forwards the text to an AI Agent, uses Google Gemini as the language model, and returns the generated response to the user.

The project is designed for local development with n8n running in Docker. Because Telegram webhooks must be reachable from the public internet, ngrok is used to expose the local n8n instance during development.

## Workflow Summary

1. Telegram receives a message from a user.
2. The Telegram Trigger node starts the workflow.
3. The message text is passed to the AI Agent node.
4. Google Gemini generates a response.
5. The Telegram Send node replies to the same chat.

## What Was Built in n8n

The work completed in n8n includes:

- Telegram trigger configuration for message-based automation.
- AI agent orchestration for prompt handling.
- Google Gemini integration as the language model.
- Telegram response delivery back to the original chat.
- Local webhook exposure through ngrok for development use.

## Workflow Components

| Node                     | Purpose                                                      |
| ------------------------ | ------------------------------------------------------------ |
| Telegram Trigger         | Starts the workflow when a new Telegram message arrives.     |
| AI Agent                 | Processes the incoming text and prepares the response logic. |
| Google Gemini Chat Model | Provides the model used by the agent.                        |
| Send a text message      | Sends the final response back to Telegram.                   |

## Local Development Architecture

The project is intended to run locally with the following setup:

- n8n runs inside Docker on your local machine.
- ngrok exposes the local n8n webhook endpoint to the internet.
- Telegram uses the ngrok URL to deliver webhook events.
- n8n receives the event, processes it, and sends the response back to Telegram.

## Important Notes

- The chat ID used in the send node is a Telegram user or chat identifier, not a secret token.
- Node IDs, workflow IDs, webhook IDs, and credential IDs in the JSON export are technical identifiers used by n8n.
- Placeholder values such as credential IDs and webhook IDs should be replaced before production use.

## Requirements

- Docker
- n8n
- Telegram bot token
- Google Gemini API credentials
- ngrok

## Setup Checklist

1. Run n8n locally in Docker.
2. Configure the Telegram bot credentials in n8n.
3. Configure the Google Gemini credentials in n8n.
4. Start ngrok and expose the local n8n webhook port.
5. Update the webhook URL if required.
6. Test the bot by sending a message in Telegram.

## Project Purpose

This workflow is a clean example of how to combine Telegram, AI automation, and local webhook tunneling in n8n. It is useful as a starter template for chatbots, support assistants, and message-based AI tools.
