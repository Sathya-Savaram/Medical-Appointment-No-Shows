# Medical-Appointment-No-Shows

# Task 1: Data Cleaning and Preprocessing

## 📌 Objective
Clean and prepare a raw healthcare dataset by identifying and handling null values, removing duplicates, fixing inconsistent formats, and making it ready for analysis.

---

## 🧰 Tools Used
- Python (Pandas)
- Google Colab

---

## 📂 Dataset Info
- **Name**: Medical Appointment No Shows
- **Source**: [Kaggle – Link](https://www.kaggle.com/datasets/joniarroba/noshowappointments)
- **Original Rows**: 110,527
- **Final Rows after Cleaning**: 110,519

---

## 🧼 Cleaning Summary
- Renamed columns to lowercase with underscores
- Converted `ScheduledDay` and `AppointmentDay` to datetime format
- Removed rows with unrealistic ages (<0 or >100)
- Standardized gender column (capitalized values)
- Clipped `Handcap` values greater than 1
- Converted `PatientId` and `AppointmentId` to string to avoid scientific notation
- Renamed `No-show` column to `no_show`
- Removed duplicate rows
- Checked for and confirmed no missing values

---

## 📁 Files Included
- `task_1_cleaning.ipynb` → Cleaning code (Google Colab notebook)
- `noshow_cleaned.csv` → Cleaned dataset
- `README.md` → Task summary (this file)

---

## ✅ Deliverables
- ✅ Cleaned dataset
- ✅ Summary of changes (this README)

---

## 🚀 Status
✅ Task Complete  
📌 Ready for Task 2
