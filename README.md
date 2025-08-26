# JwtAthDotNet9

This project demonstrates how to implement **JWT Authentication** with **Role-Based Authorization**, **Access Tokens**, and **Refresh Tokens** using **.NET 9**. It also includes integration with a **database using Entity Framework Core with Migrations**.

## 🔐 Features

- JWT Access Token generation and validation
- Refresh Token logic for renewing expired tokens
- Role-based authorization
- Secure API endpoints
- User registration & login
- Password hashing
- Entity Framework Core integration with database migrations
- Clean and modular ASP.NET Core Web API architecture

## 🛠️ Tech Stack

- .NET 9
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server (or your preferred RDBMS)
- JWT (JSON Web Tokens)
- AutoMapper (optional)
- FluentValidation (optional)

## 🧩 How it works

1. **User Registration**: New users are registered and stored in the database with hashed passwords and roles.
2. **Login**: Authenticated users receive a JWT access token and a refresh token.
3. **Access Token**: Used to access protected endpoints.
4. **Refresh Token**: Used to obtain a new access token without re-logging in.
5. **Role Authorization**: Access to certain endpoints is restricted by role.

## 🚀 Getting Started

### Prerequisites

- .NET 9 SDK
- Visual Studio 2022+ or VS Code
- SQL Server or local DB instance

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/NamLongVu/JwtAthDotNet9.git
   cd JwtAthDotNet9
