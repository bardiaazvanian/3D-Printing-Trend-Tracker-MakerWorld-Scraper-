# 🖨️ 3D Printing Trend Tracker (Creality Cloud to Telegram)

![n8n](https://img.shields.io/badge/n8n-Workflow-ff6d5a?style=for-the-badge&logo=n8n)
![Telegram](https://img.shields.io/badge/Telegram-Bot-2CA5E0?style=for-the-badge&logo=telegram)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

## 🚀 Overview

This **n8n automation workflow** serves as a market research tool for 3D printing businesses. It automatically scrapes the **Creality Cloud API** to fetch the latest 3D models, filters them based on popularity (User Engagement), and instantly notifies a **Telegram Channel** with the best finds.

Instead of manually scrolling through thousands of models to find trends, this bot delivers the "winners" directly to your phone.

## ✨ Key Features

* **API Scraping:** Bypasses the frontend to fetch raw JSON data directly from Creality Cloud's recommendation engine.
* **Smart Filtering:** Automatically discards low-engagement models.
    * *Condition:* Only models with **100+ Likes** pass through.
* **Data Cleaning:** Extracts and maps only relevant data (Title, High-Res Cover Image, Direct Link).
* **Visual Notifications:** Sends a photo message to Telegram with the model's cover image, title, and a direct link to the STL file.

## 🛠️ Workflow Architecture

The pipeline consists of 5 main stages:

1.  **HTTP Request:** Sends a `POST` request to `crealitycloud.com` with browser headers to mimic a real user.
2.  **Split Out:** Separates the array of products into individual data items.
3.  **Edit Fields:** Simplifies the JSON structure, keeping only `Name`, `Like-Count`, `Cover URL`, and constructs the `Product Link`.
4.  **Filter:** The Gatekeeper. Drops any item where `like-Count < 100`.
5.  **Telegram Bot:** Sends the surviving "Viral" models to the specified channel.

## 📦 How to Use

### Prerequisites
* An instance of [n8n](https://n8n.io/) (Self-hosted or Cloud).
* A Telegram Bot Token (from [@BotFather](https://t.me/BotFather)).
* A Telegram Channel ID (where the bot is an Admin).

### Installation

1.  **Clone or Download** this repository.
2.  Open your n8n dashboard.
3.  Click **"Import Workflow"** and select the `.json` file from this repo.
4.  Open the **Telegram Node**.
    * Create a new Credential using your Bot Token.
    * Update the `Chat ID` field with your own Channel ID.
5.  **Activate** the workflow!

## ⚙️ Configuration details

| Node | Setting | Description |
| :--- | :--- | :--- |
| **HTTP Request** | `Limit: 20` | Fetches 20 items per run. Can be increased in the JSON body. |
| **Filter** | `>= 100` | The threshold for likes. Modify this value to make criteria stricter or looser. |

## 👨‍💻 Author

**Bardia Azvanian** *Solo AI Builder & Full-Stack Engineer*

---
*Note: This tool is for educational and market research purposes only.*
