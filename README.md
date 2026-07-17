# 📦 AIU Parcel Tracker System

A modular Java desktop application designed to streamline and automate university parcel management. The system provides secure admin authentication, parcel logging, status tracking, and automated calculation of holding fines.

---

## 🚀 Key Features

* **Secure Authentication**: Hardcoded administrative access gatekeeping system controls.
* **Dynamic Logging**: Segregated tracking modules for incoming and collected packages.
* **Fine Calculation Engine**: Automated fee assignment for over-extended parcel storage.
* **Search & Analytics**: Multi-parameter search tools with real-time parcel room capacity metrics.

---

## 👥 Team & Feature Contributions

This project was developed collaboratively. Each team member owned specific code components and architectural features:

* **Ousman Z Trawally**
  * Core structure of `ParcelTrackerSystem.java` (Part 1).
  * Implemented system class fields, the master `main()` engine, and foundational GUI navigation (`showMainMenu()`, `showAdminMenu()`).

* **Md Junayed Hossain Ratul**
  * Backend operational flows in `ParcelTrackerSystem.java` (Part 2).
  * Built the secure `adminLogin()` handler, `addParcel()` data entry pipeline, and state updates via `markAsCollected()`.

* **Mahmudul Hasan Sowrov**
  * Object-Oriented foundations in `Parcel.java` and `IncomingParcel.java`.
  * Designed the abstract parent architecture and engineered the core business logic for fine calculations.

* **Daniel Abdouroihamane Ibrahim Mhadji**
  * Search, analytical engines in `CollectedParcel.java`, and `ParcelTrackerSystem.java` (Part 3).
  * Programmed tracking modules (`trackParcel()`, `findParcel()`), list renderers (`viewAllParcels()`), and room utilization metrics (`showParcelRoomInfo()`).

---

## 📂 System Architecture

```text
aiu-parcel-tracker-java-project/
├── src/
│   ├── ParcelTrackerSystem.java  # Main system coordinator & UI workflows
│   ├── Parcel.java               # Abstract base representation of a package
│   ├── IncomingParcel.java       # Subclass handling newly arrived logs & fees
│   └── CollectedParcel.java      # Subclass preserving pickup historical logs
├── report/
│   └── AIU_Parcel_Tracker_Report.pdf  # Comprehensive system documentation
└── README.md
```

---

## 🛠️ Technical Stack & Execution

* **Language**: Java SE
* **Framework**: Java Swing & AWT (Abstract Window Toolkit)
* **IDE Tools**: Visual Studio Code / IntelliJ IDEA

### How to Run Locally

1. Clone this repository to your local machine.
2. Ensure you have Java Development Kit (JDK) installed.
3. Execute `ParcelTrackerSystem.java` through your IDE runner.
4. Access admin capabilities using username `admin` and password `aiu1234`.
