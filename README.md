# 🧾 Grocery Billing System (Python Tkinter)

##  Project Overview
The **Grocery Billing System** is a desktop-based GUI application developed using **Python and Tkinter**. It automates the billing process for a small grocery or retail store by allowing users to enter customer details, select products, calculate totals with tax, and generate a bill.

This project is suitable for **academic projects**, **Python GUI practice**, and **basic billing system demonstrations**.

---

##  Features
- User-friendly GUI built with Tkinter  
- Automatic Bill Number generation  
- Categorized products: Food, Grocery, Others  
- Automatic total and tax calculation  
- GST-style 5% tax per category  
- Bill preview inside the application  
- Bill saved as a text file (`bill.txt`)  
- Clear and Exit options  

---

##  Technology Stack
- **Language:** Python 3  
- **GUI Library:** Tkinter  
- **Modules Used:** random  

---

##  Product Categories
### Food
Bread, Candy, Hamburger, Hotdog, Sandwich  

### Grocery
Rice, Wheat, Food Oil, Salt, Sugar  

### Others
Gatorade, Coke, Juice, Waffer, Biscuits  

Each category:
- Calculates subtotal independently  
- Applies 5% tax  
- Final bill includes all totals + taxes  

---

##  Application Workflow
1. Enter customer name and phone number  
2. Enter product quantities  
3. Click **Total** to calculate totals and tax  
4. Click **Generate Bill** to display and save the bill  
5. Use **Clear** to reset bill area  
6. Use **Exit** to close the application  

---

##  How to Run
### Prerequisites
- Python 3.x installed  

### Steps
```bash
python "GST BILLING PROJECT.py"
```

---

##  Output
- Bill preview displayed in the GUI  
- Bill saved locally as `bill.txt`  

---

##  Limitations
- Product prices are hardcoded  
- No database integration  
- Flat GST calculation  
- Currency formatting can be improved  

---

##  Future Enhancements
- Database support (SQLite/MySQL)  
- Dynamic product management  
- Bill printing and PDF export  
- Authentication system  

---

##  Author
**Aswin S**  
B.C.A

---

##  License
This project is open-source and intended for educational purposes.
