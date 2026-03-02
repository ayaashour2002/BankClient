# 🏦 Bank System — Full Stack Web Application

A modern, full-stack banking system built with **ASP.NET Core 8 Web API** and **Angular 20**, featuring JWT authentication, account management, fund transfers, and transaction history.

---

## ✨ Features

- **User Registration & Login** with JWT Authentication
- **Auto-generated Account Number** on registration
- **Dashboard** showing account balance and recent transactions
- **Fund Transfers** between accounts with validation
- **Transaction History** with direction indicators (incoming/outgoing)
- **Auth Guard** protecting all dashboard routes
- **HTTP Interceptor** auto-attaching Bearer token to every request
- **Responsive UI** built with Angular Material

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|---|---|
| ASP.NET Core 8 | Web API Framework |
| Entity Framework Core 8 | ORM & Database Management |
| SQL Server | Relational Database |
| JWT Bearer | Authentication & Authorization |
| BCrypt.Net | Password Hashing |
| Swagger / OpenAPI | API Documentation |

### Frontend
| Technology | Purpose |
|---|---|
| Angular 20 | Frontend Framework |
| Angular Material 20 | UI Component Library |
| RxJS | Reactive Programming |
| TypeScript 5.9 | Type-safe JavaScript |

---

## 🗄️ Database Schema

```sql
Users         → Id, FullName, Email, PasswordHash, Role, CreatedAt
Accounts      → Id, UserId, AccountNumber, Type, Balance, CreatedAt
Transactions  → Id, FromAccountId, ToAccountId, Amount, Type, Description, Date
```
---

### ⚙️ Backend Setup (BankAPI)

**1. Clone the repository**
```bash
git clone https://github.com/ayaashour2002/BankClient.git
```

```
```
---

### 🎨 Frontend Setup (BankClient)

**1. Navigate to the frontend folder**
```bash
cd BankClient
```

**2. Install dependencies**
```bash
npm install
```

**3. Update API URL in services**

Edit these 3 files and replace the port with your actual API port:
- `src/app/services/auth.service.ts`
- `src/app/services/account.service.ts`
- `src/app/services/transaction.service.ts`

```typescript
private apiUrl = 'http://localhost:5142/api/...';
```

**4. Run the Angular app**
```bash
ng serve
```

App will be available at: `http://localhost:4200`

---

## 📡 API Endpoints

### 🔐 Auth
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| POST | `/api/auth/register` | Register new user | ✅ |
| POST | `/api/auth/login` | Login & get JWT token | ✅ |

### 🏦 Accounts
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| GET | `/api/accounts` | Get current user's accounts | ✅ |
| GET | `/api/accounts/{id}` | Get account by ID | ✅ |

### 💸 Transactions
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| POST | `/api/transactions/transfer` | Transfer money | ✅ |
| GET | `/api/transactions/history/{accountId}` | Get transaction history | ✅ |

---

## 🔒 Security

- Passwords are hashed using **BCrypt** before storage
- All protected endpoints require a valid **JWT Bearer token**
- Tokens expire after **7 days**
- **Auth Guard** prevents unauthorized access to frontend routes
- **HTTP Interceptor** automatically attaches the token to every API request

---
