<div align="center">

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/LANG-ENGLISH-0969DA?style=for-the-badge&logo=googletranslate&logoColor=white" alt="English" /></a>
  &nbsp;
  <a href="README.pt-BR.md"><img src="https://img.shields.io/badge/LANG-PORTUGU%C3%8AS%20(BR)-24292F?style=for-the-badge&logo=googletranslate&logoColor=white" alt="Português (BR)" /></a>
</p>

```text
  ____  _____ _____ ____   ___    ____    _    _   _ _  __
 |  _ \| ____|_   _|  _ \ / _ \  | __ )  / \  | \ | | |/ /
 | |_) |  _|   | | | |_) | | | | |  _ \ / _ \ |  \| | ' / 
 |  _ <| |___  | | |  _ <| |_| | | |_) / ___ \| |\  | . \ 
 |_| \_\_____| |_| |_| \_\\___/  |____/_/   \_\_| \_|_|\_\

 :: BANKING SYSTEM v1.0 - TERMINAL EDITION ::
```

> _"Access the banking mainframe and manage your finances in Go!"_ 📟

---

```text
🎮 [ B O O T _ S E Q U E N C E ]
> STARTING_SYSTEM..................... [OK]
> LOADING_GO_MODULES.................. [OK]
> CHECKING_OOP_INTEGRITY.............. [OK]
> SYSTEM_READY.
```

</div>

<br>

## 💾 [ ABOUT THE SYSTEM ]

This project is built entirely in **Go (Golang)**, focused on applying **Object-Oriented Programming (OOP)** concepts in a language without traditional classes. Through this CLI (Command Line Interface), you can simulate real banking operations directly in the terminal.

---

## 🕹️ [ FEATURES ]

- [x] **Account Creation**: Checking and Savings accounts.
- [x] **Core Operations**: Withdrawals, deposits, and balance checks.
- [x] **Transfers**: Send funds between accounts.
- [x] **Bill Payments**: Uses Go interfaces so payments work with any valid account type.
- [x] **Encapsulation**: Protects account balance from direct external mutation.

---

## ⚙️ [ GO FEATURES USED ]

This banking simulator leverages the following Go language features:

*   **`Structs` (Data Structures):** Core building blocks replacing classic "Classes".
    *   `Titular`: Holds customer data (Name, Tax ID, Occupation).
    *   `ContaCorrente` / `ContaPoupanca`: Embed `Titular` via composition and track branch, account number, and `saldo` (balance).
*   **Pointer Receiver `Methods` (`*`):** `Depositar`, `Sacar`, and `Transferir` use pointer receivers to mutate the real balance in memory.
*   **`Interfaces` (Polymorphism):** The `verificarConta` interface allows `PagarBoleto` to accept both `ContaCorrente` and `ContaPoupanca` without duplicating code.
*   **Standard `fmt` Package:** Used for terminal I/O, string formatting, and printing statements.

---

## 🚀 [ OPERATION MANUAL ]

### Prerequisites
* **Go** compiler installed on your machine.

### How to Run

**1. Clone the repository:**
```bash
git clone https://github.com/luci-jr/Retro-Bank.git
```

**2. Enter the project directory:**
```bash
cd Retro-Bank
```

**3. Run the application:**
```bash
go run retroBank.go
```

---

## 🖨️ [ EXPECTED OUTPUT ]

When executed, the terminal displays operations styled like a classic CRT monitor:

```text
Deposito realizado com sucesso!
Saldo atual: R$ 1000
Pagamento de boleto realizado com sucesso!
Saldo atual: R$ 500
--- Saldo final: R$ 500 ---

Deposito realizado com sucesso!
Saldo atual: R$ 2000
Saldo insuficiente para Pagamento de boleto 
O saldo se mantem em: R$ 10
--- Consulta final: R$ 10 ---
```

---

<div align="center">
  <i>Built while studying the Go Track. End of File (EOF).</i> 👾
</div>
