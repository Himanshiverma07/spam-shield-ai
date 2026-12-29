# Spam Shield AI

**Spam Message Detector** is a student mini project for checking suspicious SMS, email, and OTP messages. It points out message details that may deserve attention and suggests a next step. It can be wrong, so use it as a helper and verify important messages with the official sender.

**Live demo:** [himanshi-spam-detector-20261125.netlify.app](https://himanshi-spam-detector-20261125.netlify.app/)

## What it does

- Accepts email, SMS, and OTP text in English, Hindi, and Hinglish.
- Uses a bundled machine learning model and contextual rules by default; no API key is required for the default mode.
- Masks recognized verification codes in the browser before the message is sent to the analysis server. Avoid pasting personal or sensitive information.
- Includes optional provider adapters. See [SETUP.md](SETUP.md) for local setup and configuration.

## Source and attribution

The bundled classifier is derived from the SMS Spam Collection. Dataset and font attribution details are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The raw message dataset is not included in this repository.
