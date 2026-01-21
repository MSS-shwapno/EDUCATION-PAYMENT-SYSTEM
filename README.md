🌟 Education Payment System
│
├─ 🧑 Student Web App (Blue)
│   │
│   ├─ 📝 Create Profile
│   │    ├─ 🏫 Select Institute
│   │    ├─ 📚 Class / Semester
│   │    ├─ 🏛 Section / Department
│   │    └─ 🆔 Roll / Student ID
│   │
│   ├─ 📊 Dashboard
│   │    ├─ ⏳ Upcoming Fees
│   │    ├─ 💰 Payment History
│   │    └─ 📢 Notices
│   │
│   ├─ 🔔 Receive Notifications
│   │    ├─ 🎓 Admission Fee
│   │    ├─ 🏫 Monthly Tuition Fee
│   │    ├─ 📝 Exam Fee
│   │    └─ 📌 Other Announcements
│   │
│   ├─ 💵 View & Pay Fee
│   │    ├─ Fee Type / Amount / Due / Late Policy
│   │    └─ Pay Online:
│   │         ├─ 🟦 Bikash
│   │         ├─ 🟪 Nagad
│   │         ├─ 🟩 Rocket
│   │         └─ 💳 Card Payment (Visa/Master)
│   │
│   └─ 📄 Download Receipt (Auto PDF)
│        ├─ 🆔 Transaction ID
│        ├─ 🧑 Student Details
│        ├─ 🏫 Institute Details
│        └─ 💰 Fee Breakdown
│
├─ 🏢 Institute Admin Panel (Orange)
│   │
│   ├─ 🔑 Login / Authentication
│   │
│   ├─ 📝 Create Fee Notice
│   │    ├─ Fee Type (Admission/Tuition/Exam/Other)
│   │    ├─ Set Amount
│   │    ├─ Select Class / Department
│   │    ├─ Select Section
│   │    ├─ Individual Roll (Optional)
│   │    └─ Publish Notice
│   │
│   ├─ 👨‍🎓 Student Management
│   │    ├─ Add Students
│   │    ├─ Edit Details
│   │    └─ Bulk Import (Excel)
│   │
│   ├─ 💵 Payment Dashboard
│   │    ├─ Paid
│   │    ├─ Pending
│   │    └─ Due
│   │
│   └─ 📊 Reports
│        ├─ Daily Collection
│        ├─ Monthly Report
│        ├─ Class-wise Report
│        └─ Download PDF/Excel
│
├─ 💻 Backend Server (Green)
│   │
│   ├─ Databases
│   │    ├─ Student Profiles
│   │    ├─ Institutes
│   │    ├─ Fee Notices
│   │    └─ Transaction Logs
│   │
│   ├─ ⚙️ Matching Engine
│   │    └─ Maps Notices → Relevant Students
│   │
│   ├─ 🔔 Notification Service
│   │    ├─ App Notification
│   │    ├─ Email Alert
│   │    └─ SMS Alert (optional)
│   │
│   └─ 💳 Payment Verification
│        ├─ Payment Status Check
│        ├─ Fraud Prevention
│        └─ Auto Update Dashboard
│
└─ 🌐 Payment Gateway Layer (Purple)
     ├─ 🟦 Bikash API
     ├─ 🟪 Nagad API
     ├─ 🟩 Rocket API
     └─ 💳 Card Payment (SSLCommerz / PortWallet / AamarPay)
