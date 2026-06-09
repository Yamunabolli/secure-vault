# 🔐 Secure Vault

A secure client-side password manager built with Next.js, TypeScript, and the Web Crypto API.

The application allows users to securely store, view, search, and manage secrets such as passwords, credentials, and notes using client-side encryption.

---

# Features

## Authentication

- Master password required to unlock vault
- Password validation before unlock
- Vault automatically locks on page refresh
- Encryption key is never stored

## Secret Management

- Add new secrets
- View stored secrets
- Show / Hide passwords
- Delete secrets
- Search secrets by name or username

## Password Generator

- Generate strong random passwords
- Includes:
  - Uppercase letters
  - Lowercase letters
  - Numbers
  - Special characters

## Security

- AES-GCM encryption
- PBKDF2 key derivation
- Unique IV generation
- Client-side encryption
- No backend required

---

# Tech Stack

- Next.js 16
- React
- TypeScript
- Web Crypto API
- Local Storage
- CSS

---

# Project Structure

```text
src/
│
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
│
├── components/
│   ├── Header.tsx
│   ├── UnlockVault.tsx
│   ├── SecretForm.tsx
│   └── SecretList.tsx
│
├── utils/
│   ├── crypto.ts
│   ├── storage.ts
│   └── passwordGenerator.ts
│
└── types/
    └── secret.ts
```

---

# Security Architecture

## Master Password

The master password is never stored.

When the user unlocks the vault:

```text
Master Password
      ↓
PBKDF2
      ↓
AES Encryption Key
```

The generated key remains only in memory.

---

## PBKDF2

PBKDF2 is used to derive a secure encryption key from the user's master password.

Configuration:

- Hash: SHA-256
- Iterations: 100,000
- Salt: Application salt

Benefits:

- Protects against brute-force attacks
- Slows down password guessing attempts

---

## AES-GCM

AES-GCM is used for encryption and decryption.

Benefits:

- Strong encryption
- Data integrity verification
- Industry-standard algorithm

---

## Local Storage

Secrets are stored only after encryption.

Stored format:

```json
{
  "id": "uuid",
  "iv": [12, 45, 78],
  "data": [102, 55, 99]
}
```

Passwords are never stored as plain text.

---

# Application Flow

```text
Unlock Vault
      ↓
Derive Encryption Key
      ↓
Load Encrypted Secrets
      ↓
Decrypt Secrets
      ↓
Display Secrets
      ↓
Add / Search / Delete
      ↓
Encrypt Before Save
```

---

# Installation

Clone repository:

```bash
git clone <repository-url>
```

Move to project:

```bash
cd secure-vault
```

Install dependencies:

```bash
npm install
```

Start development server:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

---

# Build Project

```bash
npm run build
```

Run production build:

```bash
npm start
```

---

# Assumptions

- User remembers master password
- Application is client-side only
- Browser supports Web Crypto API
- No server-side storage required

---

# Future Improvements

- Edit existing secrets
- Categories and tags
- Password strength meter
- Export / Import vault
- Biometric authentication
- Cloud synchronization
- Session timeout auto-lock
- Dark mode support

---

# Author

Yamuna Bolli

Frontend Developer

Tech Stack:
- React
- Next.js
- TypeScript
- JavaScript