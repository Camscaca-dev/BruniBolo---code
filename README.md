
<h1 align="center">🎂 BruniBolo</h1>
<p align="center"><em>Where code meets cake.</em></p>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development-yellow" />
  <img src="https://img.shields.io/badge/stack-[HTML%20%7C%20CSS%20%7C%20JS]-blue" />
</p>

## 📖 About
BruniBolo is a bakery-themed web application built as part of an academic project in Programming, Databases and Software Engineering. This repository contains the **source code**. 

📚 Full documentation: [BruniBolo Docs](https://github.com/Camscaca-dev/Brunibolo)

## ✨ Features
- [ ] User sign-up and login
- [ ] [Product / cake catalog]
- [ ] [Orders]
- [ ] [Other feature]

## 🛠️ Tech Stack
- **Language:** TypeScript
- **Runtime:** [Bun]
- **Database:** SQLite

## 🚀 Getting Started
```bash
git clone https://github.com/BrunaScv/BruniBolo---code.git
cd BruniBolo---code
[install / run commands]
```

## 🔐 Admin Access

For security reasons, the sign-up form **does not** include an admin field. Every new account is automatically created with the default `user` role.

To promote your account to administrator, first run the project and register normally. Then use one of the two methods below.

### Option 1: Using a SQLite viewer (recommended)

1. Open `src/db.sqlite` in a SQLite viewer such as [DB Browser for SQLite](https://sqlitebrowser.org/).
2. Go to the **Execute SQL** tab.
3. Run the following query, replacing `YOUR_USERNAME` with the exact username you registered:

```sql
UPDATE users SET role = 'admin' WHERE username = 'YOUR_USERNAME';
```

4. Confirm the change:

```sql
SELECT id, username, role FROM users;
```

### Option 2: Via code (temporary)

Add this block to `index.ts`, run the project once, and **then remove it**:

```ts
db.query(`
  UPDATE users SET role = 'admin' WHERE username = ?
`).run("YOUR_USERNAME");
```

> ⚠️ **Important:** remove this block after the first run. Otherwise, the same update will be executed every time the server starts, adding unnecessary load to the API.

## 🎨 Design & Modeling
- [Interactive mockup](https://app.moqups.com/dANmbJvWfljFyLejhYIpn1phtyuILCdl/view/page/a5bb8063d)
- [UML class diagram](https://github.com/Camscaca-dev/Brunibolo/blob/main/umlclasse.png)

## 🗺️ Roadmap
- [x] Documentation and modeling
- [ ] [Current task]
- [ ] [Next task]

## 👩‍💻 Authors
Camila Moreno da Silva & Bruna de Souza Carvalho Vieira · [GitHub](https://github.com/Camscaca-dev) · [GitHub](https://github.com/BrunaScv)

