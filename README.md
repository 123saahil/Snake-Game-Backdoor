# Snake Game Backdoor (Cybersecurity Demo)

**Disclaimer:** This project is for **educational and cybersecurity demonstration purposes only**. Do **not** use it on unauthorized systems or networks. Misuse may be illegal.

---

## Overview

This repository contains a proof-of-concept backdoor embedded within a **Snake Game** interface. It demonstrates a **client-server architecture** where the client auto-connects to a server and can execute specific commands such as:

- Capture webcam images
- List files in the current directory
- (Optional) Capture screenshots

The main purpose is to **showcase cybersecurity concepts in a controlled environment**.

---

## Features

- **Client-side:**
  - Runs a Snake game using `pygame`.
  - Automatically connects to the server on startup.
  - Captures webcam images.
  - Lists current directory contents.
  - Handles commands from the server dynamically.

- **Server-side:**
  - Accepts multiple client connections concurrently.
  - Sends commands (`capture`, `dir`) to connected clients.
  - Receives files and prints client responses.
  
---

## Requirements

- Python 3.8+
- Libraries:
  - `pygame`
  - `opencv-python`
  - `pyautogui`

Install dependencies via:

```bash
pip install pygame opencv-python pyautogui

