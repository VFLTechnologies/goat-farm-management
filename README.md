# 🐐 Goat Farm Management System

![.NET](https://img.shields.io/badge/.NET-7.0-512BD4?style=flat&logo=dotnet)
![Angular](https://img.shields.io/badge/Angular-16-DD0031?style=flat&logo=angular)
![Azure](https://img.shields.io/badge/Azure-Cloud-0078D4?style=flat&logo=microsoftazure)
![SQL Server](https://img.shields.io/badge/SQL_Server-2019-CC2927?style=flat&logo=microsoftsqlserver)
![License](https://img.shields.io/badge/License-MIT-green)

> Full-stack livestock farm management platform — health records, breeding, milk production & P&L.  
> Built by **[VFL Technologies](https://www.upwork.com/agencies/1610599658065547264/)** for Bakrewala — Indore's first hi-tech Beetal Goat Farm.

---

## 📌 Overview

A comprehensive digital platform that tracks every animal from birth to sale. Designed for commercial goat farms managing Beetal and other livestock breeds, with full support for health records, vaccination scheduling, breeding cycles, milk production analytics, and real-time farm financial reporting.

**Outcome delivered:**
- ✅ 60% reduction in manual record-keeping
- ✅ Zero missed vaccinations (automated SMS alerts)
- ✅ Full herd visibility in one dashboard
- ✅ Real-time P&L per animal

---

## ✨ Features

| Module | Description |
|--------|-------------|
| 🐐 Animal Profiles | Individual records: breed, DOB, weight, lineage, photos |
| 💉 Health & Vaccination | Health history, vet visits, vaccination scheduler + SMS alerts |
| 🔬 Breeding Management | Breeding cycle planner, pregnancy tracking, kidding records |
| 🥛 Milk Production | Daily milk log per animal, trend charts, yield analytics |
| 🌾 Feed Inventory | Feed stock management, daily consumption, cost tracking |
| 💰 Farm P&L | Revenue vs cost per animal, monthly/yearly financial reports |
| 🛒 Sales & Purchases | Animal buying/selling records with price history |
| 📄 Reports | Export herd reports to PDF and Excel |
| 🔔 Alerts | SMS/WhatsApp alerts for health events and vaccination due dates |

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | ASP.NET Core 7, C#, Web API, Entity Framework Core |
| **Frontend** | Angular 16, TypeScript, Bootstrap 5, Chart.js |
| **Database** | SQL Server 2019, Stored Procedures, T-SQL |
| **Cloud** | Azure App Service, Azure Blob Storage (animal photos) |
| **Auth** | JWT Bearer Token, Role-based (Owner / Manager / Worker) |
| **Reports** | iTextSharp (PDF), EPPlus (Excel) |
| **Notifications** | Twilio SMS / WhatsApp Business API |
| **Charts** | Chart.js, ngx-charts |

---

## 🏗 Project Structure

```
goat-farm-management/
├── GoatFarm.API/                  # ASP.NET Core Web API
│   ├── Controllers/
│   │   ├── AnimalsController.cs
│   │   ├── HealthRecordsController.cs
│   │   ├── BreedingController.cs
│   │   ├── MilkProductionController.cs
│   │   ├── FeedInventoryController.cs
│   │   └── ReportsController.cs
│   ├── Models/
│   │   ├── Animal.cs
│   │   ├── HealthRecord.cs
│   │   ├── VaccinationSchedule.cs
│   │   ├── BreedingRecord.cs
│   │   ├── MilkLog.cs
│   │   └── FarmFinancials.cs
│   ├── Services/
│   │   ├── IAnimalService.cs
│   │   ├── IHealthService.cs
│   │   ├── IReportService.cs
│   │   └── INotificationService.cs
│   └── Data/
│       └── FarmDbContext.cs
├── GoatFarm.Angular/              # Angular 16 Frontend
│   └── src/app/
│       ├── herd-dashboard/
│       ├── animal-profile/
│       ├── health-records/
│       ├── milk-production/
│       ├── farm-financials/
│       └── reports/
├── screenshots/
└── README.md
```

---

## 📸 Screenshots

> Add screenshots of your running application here

| Herd Dashboard | Animal Profile |
|----------------|----------------|
| ![Dashboard](screenshots/herd-dashboard.png) | ![Animal](screenshots/animal-profile.png) |

| Milk Production Analytics | Farm P&L Report |
|--------------------------|-----------------|
| ![Milk](screenshots/milk-analytics.png) | ![PnL](screenshots/farm-pnl.png) |

---

## 🚀 Getting Started

### Backend Setup
```bash
git clone https://github.com/VFLTechnologies/goat-farm-management.git
cd GoatFarm.API
# Update appsettings.json with your SQL Server connection string
dotnet restore
dotnet ef database update
dotnet run
# API runs at https://localhost:7002
```

### Frontend Setup
```bash
cd GoatFarm.Angular
npm install
ng serve
# App runs at http://localhost:4200
```

---

## 🌟 About the Client — Bakrewala

This system was built for [Bakrewala](https://bakrewala.com/), Indore's first hi-tech Beetal Goat Farm, located in Karnawad, Dewas, Madhya Pradesh. The farm specializes in premium Beetal goat breeding, AI breeding services, and farmer training.

---

## 📧 Contact

**VFL Technologies** — Full Stack .NET Core & Azure Agency  
📍 Indore, Madhya Pradesh, India  
🔗 [Upwork Profile](https://www.upwork.com/agencies/1610599658065547264/)
