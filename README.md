<div align="center">
<img width="1200" height="320" alt="Expiry-Aware Pharmacy Stock and Billing System" src="https://github.com/user-attachments/assets/062ad069-82d3-415f-bd9a-1fa2df4e1c46" />

![Assembly](https://img.shields.io/badge/ASSEMBLY-x86%20MASM-6E4C13?style=for-the-badge&logo=intel&logoColor=white)
![Win32](https://img.shields.io/badge/WIN32-GUI-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Visual Studio](https://img.shields.io/badge/VISUAL%20STUDIO-2022-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
![Platform](https://img.shields.io/badge/PLATFORM-Windows%20x86-1f2937?style=for-the-badge)
![Course](https://img.shields.io/badge/COURSE-EL--2003%20COAL-orange?style=for-the-badge)

![Medicines](https://img.shields.io/badge/Medicines-up%20to%2030-2dd4a7?style=flat-square)
![Batches](https://img.shields.io/badge/Batches-up%20to%2060-3b82f6?style=flat-square)
![Menu](https://img.shields.io/badge/Menu%20options-11-8b5cf6?style=flat-square)
![Procedures](https://img.shields.io/badge/Procedures-~65-f59e0b?style=flat-square)
![Tests](https://img.shields.io/badge/Test%20cases-23%2F23%20passed-22c55e?style=flat-square)

**Can a pharmacy stop medicines from expiring unsold, and never run out of the popular ones?**

[Features](#-features) · [Interface](#-interface) · [How it works](#-how-it-works) · [Run it](#-run-it) · [Testing](#-testing) · [Team](#-team)

</div>

---

## 👋 About

Pharmacies lose money in two ways: medicines **expire unsold**, and popular medicines **run out**. On a paper register it is easy to sell the *newer* batch first and let the older one expire.

This project is a complete **pharmacy stock and billing system written entirely in x86 assembly (MASM)** using the plain **Win32 API**, with no Irvine32 and no GUI framework. Every medicine can have many batches, each with its own quantity and expiry date. When a medicine is sold, the program always takes stock from the **batch that expires first** and **never sells an expired batch**.

It also prints bills with a discount, reports how much money is at risk from expiry, suggests what to reorder, and saves everything to a file after every change.

> Built for the **EL-2003 Computer Organization and Assembly Language (COAL) Lab**, FAST-NUCES Karachi, Fall 2026 (Group **BDS-3A-04**).

---

## ✨ Features

| | Feature | What it does |
|---|---|---|
| 🔐 | **Date and login** | Asks for today's date (checked as a real date, leap years included), then a masked password with **3 attempts**. |
| 💊 | **Add Medicine** | Stores ID, name and price. Rejects duplicate IDs and duplicate names. |
| 📦 | **Add Batch / Restock** | Adds a quantity and expiry date to a medicine and warns if the batch is already expired. |
| 👁️ | **View Stock** | Shows every medicine, its usable stock and each batch. Red means expired, yellow means expires within 30 days. |
| 🔎 | **Search** | Find a medicine by ID or by name (not case sensitive). |
| ✏️ | **Update / Delete** | Change a price, or delete a medicine and all its batches after a Yes/No confirmation. |
| 🔃 | **Sort** | Bubble sort by name (A to Z) or price (low to high). Batch links stay correct after every swap. |
| 🧾 | **Sell and Bill** | Up to 10 items per bill, earliest-expiry-first, stock check, **5% discount at Rs. 1000 or more**, printed receipt, automatic stock update. |
| 🔴 | **Expiry Loss Report** | Lists expired and soon-to-expire batches with their rupee value and the total money at risk. |
| 🟡 | **Reorder Suggestion** | Lists medicines with fewer than 10 usable units, fast sellers first, with a suggested order quantity. |
| 📊 | **Daily Sales Report** | Number of bills, items sold, total sales and the highest bill of the day. |
| 💾 | **Auto-save** | Saves to `pharmacy_data.bin` after every change and on exit. A damaged file is detected on load instead of crashing the program. |

**Safety and validation**

- Menu buttons stay **disabled until login** is finished.
- Other menu options are **blocked while a bill is open**.
- Wrong input shows an error box and keeps the cursor in the wrong field. The program does not crash.
- Limits keep money maths inside 32 bits: price up to Rs. 50,000, quantity up to 5,000 per entry, bill up to Rs. 100,000,000.
- A new day resets the daily sales totals but keeps all medicines and batches.

---

## 🖥️ Interface

The window is built directly with Win32 calls: a message loop, a window procedure and owner-drawn controls.

| Area | Description |
|---|---|
| **Left** | 11 owner-drawn menu buttons. *Expiry Loss Report* is light red, *Reorder Suggestion* is light yellow. Today's date is shown below. |
| **Top** | An instruction line, up to 3 labelled input boxes, the **OK** button and the **Finish Bill** button (only while selling). |
| **Centre** | A black output list where every line has its own colour: 🔴 red = expired, 🟡 yellow = expires soon, 🟢 green = success, 🔵 cyan = headings. |
| **Dialogs** | Message boxes for errors, confirmations and Yes/No questions. |

### Start-up: date and password

<table>
  <tr>
    <td align="center"><img src="assets/startup-date.png" alt="Start-up date check" width="100%"/><br/><sub><b>Step 1.</b> Today's date is validated as a real date</sub></td>
    <td align="center"><img src="assets/login.png" alt="Masked password login" width="100%"/><br/><sub><b>Step 2.</b> Masked password, 3 attempts</sub></td>
  </tr>
</table>

### Main menu

<div align="center">
  <img src="assets/main-menu.png" alt="Main menu" width="70%"/>
  <br/><sub>11 menu buttons are enabled after a successful login</sub>
</div>

### View Stock

<div align="center">
  <img src="assets/view-stock.png" alt="View stock" width="85%"/>
  <br/><sub>Red = expired batch, yellow = expires within 30 days. Expired quantity is not counted as usable stock.</sub>
</div>

### Selling and billing

<div align="center">
  <img src="assets/sell-bill.png" alt="Sell and bill" width="85%"/>
  <br/><sub>Several items on one bill, 5% discount applied, stock updated automatically</sub>
</div>

### Reports

<table>
  <tr>
    <td align="center"><img src="assets/expiry-loss.png" alt="Expiry loss report" width="100%"/><br/><sub><b>Expiry Loss Report:</b> money at risk from expired and soon-to-expire stock</sub></td>
    <td align="center"><img src="assets/reorder.png" alt="Reorder suggestion" width="100%"/><br/><sub><b>Reorder Suggestion:</b> low stock, fast sellers first</sub></td>
  </tr>
</table>

<div align="center">
  <img src="assets/daily-sales.png" alt="Daily sales report" width="75%"/>
  <br/><sub><b>Daily Sales Report:</b> bills, items sold, total sales, highest bill</sub>
</div>

### Handling wrong input

<table>
  <tr>
    <td align="center"><img src="assets/error-invalid-id.png" alt="Invalid ID error" width="100%"/><br/><sub>Invalid ID is rejected</sub></td>
    <td align="center"><img src="assets/error-low-stock.png" alt="Not enough stock error" width="100%"/><br/><sub>Selling more than the usable stock is refused</sub></td>
  </tr>
</table>

---

## 🧠 How it works

### Program flow

<div align="center">
  <img src="assets/flowchart.png" alt="Program flowchart" width="75%"/>
</div>

The program is **event driven**. After start-up it sits in a message loop, and `WndProc` decides what to do for every click or key press. Each menu option sets a mode (`curMode`) and the single **OK** button runs the job that belongs to that mode.

### Sell logic: earliest expiry first

```asm
FindEarliestBatch PROC USES ebx ecx edx esi edi, medIdx:DWORD
  mov edi, -1                ; best batch so far
  mov edx, 99999999          ; its expiry date
  xor esi, esi
feLoop:
  cmp esi, batCount
  jge feDone
  mov eax, medIdx
  cmp batMed[esi*4], eax     ; wrong medicine? skip
  jne feNext
  cmp batQty[esi*4], 0       ; empty batch? skip
  je  feNext
  mov eax, batExpiry[esi*4]
  cmp eax, todayDate         ; expired batches are ignored
  jl  feNext
  cmp eax, edx               ; keep the smallest expiry date
  jge feNext
  mov edx, eax
  mov edi, esi
feNext:
  inc esi
  jmp feLoop
feDone:
  mov eax, edi               ; batch index, or -1 if none usable
  ret
FindEarliestBatch ENDP
```

`TakeStockFromBatches` calls this again and again until the whole quantity is taken, so a sale moves from one batch to the next automatically.

### Data layout

Data is held in **parallel arrays**: the same index in `medID`, `medName`, `medPrice` and `medSold` belongs to one medicine. Each batch stores the index of its medicine in `batMed`. Dates are stored as numbers like `20261231`, so a plain `CMP` compares two dates.

| Data | Size |
|---|---|
| Medicines | up to **30** |
| Batches | up to **60** |
| Medicine name | 19 characters + terminator (20-byte slot) |
| Items on one bill | up to **10** |
| "Soon to expire" window | **30 days** |
| Low-stock level | below **10** usable units |
| Discount | **5%** when subtotal is **Rs. 1000** or more |

### Assembly concepts used

| Concept | Where |
|---|---|
| Loops and conditional jumps | Menu, validation, date checks, overflow checks, sorting |
| Arrays and indexed addressing | `medID[esi*4]`, `batQty[esi*4]`, name slots at `index x 20` |
| Procedures and stack | About 65 procedures with `PROC`, `USES`, `LOCAL`, `INVOKE` |
| Win32 API | `CreateWindowExA`, `GetMessageA`, `MessageBoxA`, `SendMessageA`, `wsprintfA` and more |
| Event-driven programming | Message loop and `WndProc` (`WM_COMMAND`, `WM_DRAWITEM`, `WM_CLOSE`...) |
| Macros, strings, file I/O | `WritePart` / `ReadPart`, own `StrCopy` / `StrCompare`, `CreateFileA`, `ReadFile`, `WriteFile` |
| Arithmetic | `IMUL` for price x quantity, `DIV` for dates and the 5% discount (`subtotal / 20`) |
| Searching and sorting | Linear search, minimum search, bubble sort |

---

## 🚀 Run it

### Requirements

- Windows
- **Visual Studio 2022** with the *Desktop development with C++* workload (includes MASM)

### Build steps

1. Open `Project3/Project3.slnx` in Visual Studio (or create a new empty C++ project and add `text.asm`).
2. Set the platform to **x86 (Win32)**.
3. Make sure `text.asm` has item type **Microsoft Macro Assembler**.
4. Set the linker options:
   - **Linker > System > SubSystem:** `Windows`
   - **Linker > Advanced > Entry Point:** `start`
   - **Linker > Advanced > Image Has Safe Exception Handlers:** `No`
   - Remove `irvine32.lib` from the additional dependencies (it is **not** needed)
5. Build and run with **Ctrl + F5**.

### Using the program

1. Type today's date as `YYYYMMDD` (for example `20261201`) and press **OK**.
2. Enter the password: `pharma123`.
3. Pick any of the 11 menu options on the left.

> ⚠️ The password is a demo password, kept in the source code.

---

## 🧪 Testing

All **23 test cases** from the final report passed, including:

- Wrong and correct passwords, and three wrong tries closing the program
- Invalid dates (`20260230`) and leap-year dates (`20280229`)
- Duplicate ID, duplicate name, over-long name, invalid numbers
- Selling across two batches, selling more than the stock, selling only expired stock
- Discount check: subtotal 1500 gives discount 75 and total 1425
- Menu blocked while a bill is open
- Data kept after closing the window, and a damaged data file detected on load
- Sorting and deleting keep every batch linked to the right medicine

---

## 📁 Project structure

```
.
├── Project3/
│   ├── text.asm                 # Complete MASM source code
│   ├── Project3.slnx            # Visual Studio solution
│   ├── Project3.vcxproj         # Project file
│   └── pharmacy_data.bin        # Saved data file (created and updated by the program)
├── docs/
│   ├── COAL_Proposal_BDS-3A-04.pdf
│   └── Coal_Lab_Project_BDS_04_Final_Report.pdf
├── assets/                      # Screenshots and banner used in this README
└── README.md
```

---

## 🔮 Future work

- Read the real system date with a Windows call
- Count exact days between dates
- Several users with different passwords
- History of past bills and cancelling an item from an open bill
- Partial name search
- Supplier details in the reorder list
- Print bills on a real printer

---

## 👥 Team

**Group BDS-3A-04** · Lab Section BDS-3A · Lab Instructor: Sir Abdullah Shaikh

| Member | Roll No. | Contribution |
|---|---|---|
| **Waleed Ahmed** (Group Leader) | 25K-2517 | Data arrays and memory layout, main menu and flow, Add Medicine, Add Batch, View Stock, Search, Update/Delete, testing, GUI |
| **Muhammad Abbas** | 25K-2067 | Login, selling and billing, Expiry Loss Report, Daily Sales Report, GUI |
| **Hassan Ullah Shaikh** | 25K-2514 | Sorting, file save and load, Reorder Suggestion, colours and layout, input validation, joining all modules, GUI |

---

## 🙏 Acknowledgements

- K. R. Irvine, *Assembly Language for x86 Processors*, 8th ed., Pearson
- Microsoft Learn: MASM reference and Windows API documentation
- COAL lab manuals and lecture slides, FAST-NUCES Karachi
- Claude (by Anthropic) was used as a helping tool for debugging, the proposal and drafting the report, as disclosed in the final report. All members reviewed the work.

<div align="center">

⭐ If you found this project useful, consider giving it a star.

</div>
