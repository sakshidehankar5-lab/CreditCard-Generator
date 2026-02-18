# 💳 Credit Card Generator (C Program)

A simple C program that generates valid credit card numbers using the **Luhn algorithm**, along with random CVV and expiry dates. The program also stores generated cards in a local file and allows viewing or clearing the history.

⚠️ **Disclaimer:** This project is for educational purposes only. The generated card numbers are not linked to real accounts and must not be used for fraudulent or illegal activities.

---

## ✨ Features

* Generate credit card numbers based on user-defined first 4 digits
* Supports:

  * **Visa**
  * **MasterCard**
  * **American Express**
* Luhn algorithm validation
* Random CVV generation
* Random future expiry date generation
* Save generated cards to a file (`cards.txt`)
* View previous card history
* Clear saved card history

---

## 🧠 How It Works

### 1️⃣ Card Type Detection

Based on the first digits entered:

* `34` or `37` → American Express (15 digits)
* Starts with `4` → Visa (16 digits)
* Starts with `51–55` → MasterCard (16 digits)

### 2️⃣ Luhn Algorithm

The program calculates the final digit using the Luhn checksum formula to ensure the card number is mathematically valid.

### 3️⃣ CVV Generation

* American Express → 4 digits
* Others → 3 digits

### 4️⃣ Expiry Date

Random future date (1–5 years ahead).

---

## 📂 File Structure

```
.
├── main.c
├── cards.txt (auto-generated)
└── README.md
```

---

## 🛠️ Compilation & Execution

### Compile

```bash
gcc main.c -o card_generator
```

### Run

```bash
./card_generator
```

---

## 📋 Menu Options

```
1. Show previous cards
2. Generate new card
3. Clear card history
4. Exit
```

---

## 💾 Storage

Generated cards are saved in:

```
cards.txt
```

Each entry includes:

* Card Type
* Card Number
* CVV
* Expiry Date

---

## 📚 Learning Concepts Covered

* File handling in C (`fopen`, `fprintf`, `fgetc`)
* String manipulation
* Random number generation (`rand`)
* Time functions (`time`, `localtime`)
* Luhn algorithm implementation
* Modular programming with functions

---

## 🚀 Possible Improvements

* Input validation for non-numeric prefixes
* Better error handling
* Secure random number generation
* Masking card numbers when displaying history
* Support for more card types
* Cross-platform build support (Makefile)


