# 🏥 VitalAI — Smart Health Screening & Fitness Companion

**Built for the Ignite AI Buildathon (IAIB)**

VitalAI is an all-in-one, single-file web application (`index.html`) designed for **smart health screening, fitness calculations, child care routines, wellness reminders, and emergency SOS access**. It runs seamlessly in any browser across **phones, tablets, laptops, desktops, and Smart TVs** with zero backend setup required.

---

## 🌐 Live Demo
- **Live Website:** `https://<your-username>.github.io/vitalai-health/`
- *(Replace `<your-username>` with your GitHub username after enabling GitHub Pages.)*

---

## ✨ Key Features

1. **AI Health Screening & Clinical Triage**
   - Enter age, sex, symptom duration, vitals (**Temperature °C/°F, Heart Rate, BP, SpO2**), and symptoms.
   - Instant priority classification (**Low Risk / Moderate / High Priority**) with red-flag warnings.
   - Includes **Load Demo Healthy / High-Risk** buttons, **Voice Readout**, **Download `.TXT`**, and **Print / PDF** report support.

2. **Accurate Fitness & Body Calculators**
   - **WHO BMI** with visual gauge and Metric (`kg/cm`) / Imperial (`lb/ft-in`) toggle.
   - **Mifflin-St Jeor BMR & TDEE** calorie targets (Loss / Maintain / Gain).
   - **Balanced Daily Macros** (Protein, Carbs, Fats), **Devine Ideal Body Weight**, and **Hydration Target**.

3. **Daily Wellness Tracker & Smart Reminders**
   - Hydration bar (`+250 ml`, `+500 ml`, `-250 ml`, Reset) with **localStorage persistence**.
   - **Drink Water Reminder Timer** (`15 / 30 / 45 / 60 min` + `10s Demo`) with audio & browser notification alerts.
   - Daily habit checklist with **streak counter** and **Mood & Energy Check-in**.

4. **Special Care for Small Children**
   - Age-based targets & daily routines for **Toddler (1–3 yrs)**, **Preschool (4–5 yrs)**, and **School Age (6–12 yrs)**.
   - **Morning & Night Brushing Tracker** with **Star Rewards** and a fun **2-Minute Kid Brushing Timer**.

5. **Strict Scope-Limited AI Health & Fitness Chatbot**
   - 12+ one-tap suggested questions covering water intake, healthy habits, child care, brushing, sleep, diet, eye rest, stretching, and BMI.
   - Strictly rejects off-topic requests with: *"Sorry, we cannot process your request."*

6. **Guided Breathing, HIIT & Activity Timers**
   - **4-7-8 Relaxing Breath** visualizer with Web Audio cues.
   - Customizable **HIIT / Tabata Timer**.
   - Dedicated **2-Min Brushing**, **Jogging (10/20/30 min)**, and **60s Stretch / Eye Rest** timers.

7. **Active Emergency SOS Hub (India & Universal)**
   - One-tap active `tel:` dial links and copy buttons for **112, 108, 102, 100, 101, 1098, 181, 1075**, and **911**.
   - Personal **Emergency Info Card** (Blood Group, Guardian Phone, Allergies) + Quick First-Aid Guide.

8. **Creative Bonus Features**
   - 5 vibrant themes: **Ocean Wellness, Mint Calm, Sunset Energy, Midnight Dark, and High-Contrast TV**.
   - Personalized time-aware **Welcome Banner** with editable name and **Voice Greeting**.
   - Interactive **5-Question Health & Fitness Quiz** with instant explanations.

---

## 🛠️ Tech Stack
- **HTML5**, **CSS3**, **Tailwind CSS (CDN)**, **Vanilla JavaScript**
- **Web Speech API** (Voice welcome & report readout)
- **Web Audio API** (Timer & breathing beeps)
- **LocalStorage** (Offline progress persistence)

---

## 🚀 How to Run Locally
1. Download or clone this repository.
2. Double-click `index.html` to open it in any browser.

---

## ⚠️ Medical Disclaimer
VitalAI is an educational health screening and fitness companion built for the Ignite AI Buildathon (IAIB). It does **not** provide a medical diagnosis. In an emergency, call **108 / 112 (India)** or **911** immediately.