# 🎯 M5StickC-Plus2 Habitica Task Tracker

A pocket-sized, real-world productivity hub built for the **M5StickC-Plus2** that syncs seamlessly with your **Habitica** account over Wi-Fi. Scroll through your tasks, switch lists on the fly, and clear your real-life quests with satisfying retro 8-bit sound rewards!

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

---

## ✨ Features

* **Dynamic Multi-List Swapping:** Cycle between your **Dailies**, **Habits**, and **To-Dos** right from the device.
* **Color-Coded Dashboard:** The top screen banner shifts colors automatically so you always know which list you're viewing:
  * 🟣 **Purple** = Dailies
  * 🔵 **Blue** = Habits
  * 🟠 **Orange** = To-Dos
* **Smart Word-Wrapping:** Long task descriptions are cleanly parsed and wrapped across multiple lines instead of cutting off.
* **Retro Audio Feedback:** Plays a cheerful, 8-bit leveling-up arpeggio chime through the internal speaker the second a task is successfully completed on the server.
* **Foolproof API Parsing:** Built using standard modern JSON deserialization to ensure the item displayed on your screen matches the server ID 100% of the time.

---

## 🎮 Controls & UI Guide

| Physical Action | Device Response |
| :--- | :--- |
| **Click Side Button (BtnB)** | Scroll down to the next task in the current list. |
| **Hold Side Button (BtnB)** | Swap active lists (**Dailies ➔ Habits ➔ To-Dos**). |
| **Click Front Button (BtnA)** | Manually refresh and pull down current list updates from the server. |
| **Hold Front Button (BtnA)** | **Complete / Score Up** the targeted task (+XP & Gold!). |

---

## 🛠️ Hardware & Library Requirements

### Hardware
* **M5StickC-Plus2** (with built-in speaker/buzzer)

### Required Arduino IDE Libraries
Before flashing, open your **Library Manager** (`Sketch -> Include Library -> Manage Libraries`) and install:
1. **M5Unified** (By M5Stack)
2. **ArduinoJson** (By Benoit Blanchon) — *Make sure you are using version 7.x or newer!*

---

## 🚀 Setup Instructions

1. **Clone or Download** this repository.
2. Open `sketch_jul01a.ino` in your Arduino IDE.
3. Select your board under `Tools -> Board -> M5Stack -> M5StampS3` (or the specific configuration matching your S3 module setup).
4. Update the **CONFIGURATION** block at the very top of the script with your local network credentials and private Habitica API keys:

```cpp
// --- CONFIGURATION ---
const char* ssid     = "YOUR_WIFI_SSID";          
const char* password = "YOUR_WIFI_PASSWORD";      

const char* habiticaUser = "YOUR_HABITICA_USER_ID";   
const char* habiticaKey  = "YOUR_HABITICA_API_TOKEN";  
// ---------------------
