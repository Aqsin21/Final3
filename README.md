[README.md](https://github.com/user-attachments/files/29412689/README.md)
# 🏥 Hospital Management System

A full-featured hospital management web application built with ASP.NET Core MVC. The system enables patients to book appointments with doctors, process payments via Stripe, and allows administrators to manage the entire platform through a dedicated admin panel.

---

## ✨ Features

### Patient Side
- Browse doctors by department
- Book appointments with available doctors
- Secure online payment via **Stripe**
- Account registration and login
- Password reset via **email (SMTP)**

### Admin Panel
- Manage doctors (add, edit, delete)
- Manage departments
- Manage news & announcements
- View and manage appointments

### Role-Based Access Control
| Role | Permissions |
|------|------------|
| **Admin** | Manage doctors, departments, and news |
| **Super Admin** | Full access including admin management |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | ASP.NET Core MVC |
| ORM | Entity Framework Core |
| Database | Microsoft SQL Server |
| Authentication | Microsoft Identity |
| Payment | Stripe API |
| Mailing | SMTP (password reset) |
| Architecture | 3-Layer (Business, DAL, UI) |

---

## 🏗️ Project Structure

```
Hospital/
├── Hospital.Business/     # Business logic layer
├── Hospital.DAL/          # Data access layer (EF Core)
├── Hospital.UI/           # Presentation layer (MVC)
└── Mailing/               # Email service (password reset)
```

---

## 🚀 Getting Started

### Prerequisites
- [.NET 6+](https://dotnet.microsoft.com/)
- [SQL Server](https://www.microsoft.com/en-us/sql-server)
- [Stripe Account](https://stripe.com) (for payments)
- SMTP email credentials

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Aqsin21/Hospital.git
   cd Hospital
   ```

2. **Configure `appsettings.json`**
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Your SQL Server connection string"
     },
     "Stripe": {
       "SecretKey": "your_stripe_secret_key",
       "PublishableKey": "your_stripe_publishable_key"
     },
     "Mail": {
       "Host": "smtp.example.com",
       "Port": 587,
       "Username": "your_email",
       "Password": "your_password"
     }
   }
   ```

3. **Apply migrations**
   ```bash
   dotnet ef database update
   ```

4. **Run the application**
   ```bash
   dotnet run --project Hospital.UI
   ```

---

## ☁️ Deployment

This project was deployed on **Microsoft Azure** (App Service + Azure SQL Database).

---

## 📬 Contact

**Aqsin** — [GitHub](https://github.com/Aqsin21)
