# Auto Texter Pro

**A Python-based desktop application for automated text messaging.**

Auto Texter Pro is a lightweight desktop automation application developed entirely by **Dhruv J Prakash**. It automates repetitive text-entry tasks by selecting predefined messages, sending them at configurable intervals, tracking message usage, and maintaining a history of previously sent messages.

The application uses Python's Tkinter interface and PyAutoGUI for keyboard automation.

---
# Before You Start Reading :

## Disclaimer & Responsible Use

**Auto Texter Pro is developed and published strictly for educational, experimental, and programming-learning purposes.**

The developer, **Dhruv J Prakash**, does not endorse, encourage, recommend, or support the use of this software for unsolicited messaging, spam, harassment, disruption, or any other inappropriate activity.

The developer explicitly discourages the use of this application in public or private organizations, professional environments, commercial operations, or social media platforms where automated messaging may violate applicable rules, policies, or terms of service.

This software demonstrates Python programming concepts, graphical user interface development, keyboard automation, and message management. It is not intended to facilitate misuse or irresponsible automated communication.

**Limitation of Liability:**

The developer and original author, Dhruv J Prakash, shall not be held responsible or liable for any misuse, damages, consequences, account restrictions, disciplinary actions, or other issues arising from the use, attempted use, distribution, or modification of this software.

Anyone who downloads, accesses, modifies, or uses this software assumes full responsibility for their actions and any resulting consequences.

By using this software, you acknowledge that:
- You understand its functionality and potential risks.
- You are solely responsible for how you use or modify it.
- You will comply with applicable laws, platform policies, and terms of service.
- You will not use it to spam, harass, disrupt, or otherwise negatively affect others.

**The software is provided "AS IS", without warranties or guarantees of any kind.**

**Educational purposes only. The developer does not accept responsibility for unauthorized or harmful use of this project.**


## Features

### 1. Active Messages
- Add multiple messages to the Active Messages section.
- Each line represents one individual message entry.
- Messages are selected randomly for automated sending.
- The application attempts to avoid sending recently used messages.

### 2. Overused Message Detection
- Tracks how many times each complete message has been sent.
- Once a message has been used more than **2 times**, it is automatically moved to the Overused Messages list.
- Messages in this list are excluded from future selections.
- Usage statistics are maintained even after restarting the application.

### 3. Message History
- Displays previously sent messages.
- Maintains a rolling history of the last 50 messages.
- Helps users monitor automated messaging activity.

### 4. Automated Messaging
- Automatically types and sends the selected message.
- Uses PyAutoGUI to simulate keyboard input.
- Sends messages at predefined time intervals.

### 5. Configurable Delay
- The default messaging interval is **120 seconds (2 minutes)**.
- The inactivity setting determines when the application changes its messaging interval.
- The default inactivity threshold is **2 hours**.

### 6. Inactivity-Based Delay Adjustment
The application monitors how long it has been since the message list was last updated.

If the configured inactivity threshold is exceeded, the messaging interval automatically changes to **240 seconds (4 minutes)**.

The inactivity threshold can currently be modified directly in the Python source code.

### 7. Countdown Timer
- Displays a countdown until the next message is sent.
- Located at the bottom section of the Tkinter interface.
- Updates every second.

### 8. Start & Stop Controls
- Start and Stop buttons are available directly in the graphical interface.
- Starting automation begins the countdown.
- Stopping automation cancels the active countdown and prevents further scheduled messages.

### 9. Persistent Data Storage
The application uses a local JSON file (`texter_data.json`) to store:
- Message usage statistics.
- Overused messages.
- Last message-list update timestamp.

This allows important tracking information to persist between application sessions.

---

## Interface Overview

| Section | Description |
|---|---|
| Active Messages | Enter messages, one per line. |
| Overused Messages | Displays messages used more than twice. |
| Delay | Displays/configures the messaging interval. |
| Inactivity Hours | Sets the inactivity threshold. |
| Start | Starts automated messaging. |
| Stop | Stops automated messaging. |
| Clear All | Clears message history and usage statistics. |
| Message History | Displays the last 50 sent messages. |
| Timer | Displays the countdown to the next message. |

---

## Installation

### Requirements

- Python 3.x
- Windows or another platform supported by the required libraries.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Auto-Texter-Pro.git
```

### 2. Navigate to the Project Directory

```bash
cd Auto-Texter-Pro
```

### 3. Install Dependencies

```bash
pip install pyautogui keyboard
```

Tkinter is generally included with standard Python installations.

### 4. Run the Application

```bash
python auto_texter.py
```

---

## Configuration

The current default configuration is:

| Setting | Default Value |
|---|---|
| Messaging Delay | 120 seconds |
| Inactivity Threshold | 2 hours |
| Inactivity Delay | 240 seconds |
| Message History | 50 entries |
| Overuse Threshold | More than 2 uses |

Some configuration values can be modified directly in the source code.

---

## Important Notes

- Each line in Active Messages is treated as a separate message.
- Messages used more than twice are moved to the Overused Messages list.
- Overused messages are excluded from subsequent message selections.
- The application uses PyAutoGUI to simulate keyboard input.
- Ensure the intended text-entry application is focused before automated sending begins.
- PyAutoGUI's failsafe is enabled. Moving the mouse to the upper-left corner of the screen triggers its failsafe exception.
- The application should be used responsibly and in accordance with the rules of the platform where messages are sent.

---

## Technologies Used

- **Python** – Core programming language.
- **Tkinter** – Graphical user interface.
- **PyAutoGUI** – Keyboard automation.
- **JSON** – Local data persistence.
- **Collections (Counter & deque)** – Message tracking and history.
- **Datetime** – Inactivity monitoring and time management.
- **Keyboard** – Global keyboard shortcuts (optional).

---

## Future Development

A newer version of Auto Texter Pro is being explored, with potential improvements including:

- User-configurable default messaging intervals.
- Improved configuration management.
- Additional interface customization.
- Further improvements to message selection and tracking.

---

## Development / Ownership

**Dhruv J Prakash**

*Founder & CEO | Sole Developer*

Auto Texter Pro is an independently developed project, designed, programmed, and maintained entirely by its creator.

---
Copyright (c) 2026 Dhruv J Prakash
## License

This project is currently independently maintained. A formal open-source license may be added in a future release.

---

**Auto Texter Pro — Automating repetitive text entry, one message at a time.**
