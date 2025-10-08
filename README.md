# Hotel-Booking-Conflict-Resolution-Analysis-
# 🏨 Hotel Booking Conflict Resolution Analysis

A data-driven **Streamlit web application** designed to help hotel management teams identify booking conflicts, analyze early/late checkouts, manage room upgrades, handle no-shows with deposit implications, and maintain high data quality.  

This system provides **interactive visual analysis, financial impact calculations**, and downloadable reports (Excel and PDF) for decision-making efficiency.  

All **predictive modules use Random Forest models** to assign risk probabilities and highlight high-risk bookings.

---

## 📘 Project Overview

**Hotel Booking Conflict Resolution Analysis** automates the detection and reporting of key operational challenges in hotel booking systems.  

The dashboard offers a centralized view of:

- 🔁 **Double Booking Conflicts** – Uses Random Forest to predict high-risk overlaps and provides prioritized resolution actions  
- ⏰ **Early & Late Checkouts** – Random Forest predicts likelihood of early departures or late checkouts, with estimated revenue impact  
- 🏷️ **Room Upgrade Tracking** – Identifies bookings likely to request upgrades, helping resolve conflicts  
- 💳 **No-Show Management** – Random Forest predicts probability of no-shows and compares deposit status ($0 vs paid)  
- 📅 **Daily Occupancy Calendar** – Highlights conflicts and gaps for better planning  
- ⚠️ **Data Quality Issues** – Detects missing names, timestamps, and inconsistent booking statuses

---

## 📊 Analysis Modules (with Random Forest Risk Prediction)

- **Double Booking Detection** – Flags overlapping bookings and uses RF model to assign risk probability.  
- **Early Checkout Analysis** – Predicts risk of early checkout and calculates potential revenue loss.  
- **Late Checkout Management** – Detects late checkouts, predicts risk via RF, and calculates fees.  
- **Room Upgrade Tracking** – Uses RF model to identify bookings likely to request upgrades.  
- **No-Show & Deposit Management** – Random Forest predicts no-show probability and calculates deposit impact.  
- **Data Quality Issues** – Highlights missing or inconsistent data; risk probabilities may help prioritize fixes.  
- **Daily Room Occupancy Calendar** – Visualizes occupancy with RF-predicted high-risk days.  
- **Actionable Recommendations** – Aggregates high-risk bookings based on RF probabilities for management decisions.

---

## 🧰 Tech Stack

| Category | Technology |
|-----------|-------------|
| **Frontend / UI** | Streamlit |
| **Backend / Logic** | Python (Pandas, NumPy, Scikit-learn – Random Forest Models) |
| **Data Input** | CSV Dataset (Hotel Bookings) |
| **Reports** | Excel (OpenPyXL), PDF (FPDF) |
| **Visualization** | Streamlit DataFrames, Tables, and Interactive Tabs |
---
outpots:
---
<img width="1824" height="894" alt="image" src="https://github.com/user-attachments/assets/59c767cb-2a89-46f9-93f0-5cfbec343fcd" />
<img width="1720" height="816" alt="image" src="https://github.com/user-attachments/assets/7fba2f5f-7e96-40ee-8b65-a4ef59a748c0" />
<img width="1849" height="944" alt="image" src="https://github.com/user-attachments/assets/ebf938cb-85bc-48d4-b362-9d6c55c9b4bc" />
<img width="1854" height="918" alt="image" src="https://github.com/user-attachments/assets/5674b2a1-1185-4519-9965-c1e3638750d6" />
<img width="1832" height="928" alt="image" src="https://github.com/user-attachments/assets/626c9fde-ba4e-4b51-8743-e71ccd3a27ab" />
<img width="1851" height="522" alt="image" src="https://github.com/user-attachments/assets/00198420-84f3-4599-8aae-e75023f5267e" />
<img width="1688" height="701" alt="image" src="https://github.com/user-attachments/assets/29962908-e46f-4e23-9a60-38e9c4def4a2" />
<img width="1801" height="721" alt="image" src="https://github.com/user-attachments/assets/2737121b-0da2-47d4-853a-e2fecc7d6f3b" />
<img width="1806" height="889" alt="image" src="https://github.com/user-attachments/assets/3c2fdeb3-b4cd-474a-b457-7346641dcaf4" />
<img width="1845" height="932" alt="image" src="https://github.com/user-attachments/assets/58f5a145-28d9-4634-bc85-16498b3ce6d9" />









