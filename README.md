# Node.js Checkpoint - Advanced Back-End Development

Five introductory Node.js exercises covering console output, HTTP servers, file system operations, password generation, and email sending.

## Exercises

### 1. Hello World
- **File:** `hello-world.js`
- Prints "HELLO WORLD" to the console.
- **Run:** `node hello-world.js`

### 2. HTTP Server
- **File:** `server.js`
- Creates an HTTP server on port 3000 that responds with `<h1>Hello Node!!!!</h1>\n`
- **Run:** `node server.js` then visit http://localhost:3000

### 3. File System
- **File:** `file-system.js`
- Creates `welcome.txt` with content "Hello Node"
- Reads and logs the contents of `hello.txt`
- **Run:** `node file-system.js`

### 4. Password Generator
- **File:** `password-generator.js`
- Generates a random 12-character password using the `generate-password` package
- **Run:** `node password-generator.js`

### 5. Email Sender
- **File:** `email-sender.js`
- Sends an email using the `nodemailer` package
- **IMPORTANT:** Replace the placeholder email credentials before use
- **Run:** `node email-sender.js`

## Tech Stack

- Node.js
- npm packages: `generate-password`, `nodemailer`

## Installation

```bash
npm install
```

## Usage

Run each exercise individually:

```bash
node hello-world.js
node server.js
node file-system.js
node password-generator.js
node email-sender.js
```

## Notes

- Update email credentials in `email-sender.js` before running (use an app password for Gmail)
- `welcome.txt` is created automatically when running `file-system.js`
- The server runs on port 3000

## Folder Structure

```
.
├── hello-world.js
├── server.js
├── file-system.js
├── hello.txt
├── password-generator.js
├── email-sender.js
├── package.json
└── README.md
```
