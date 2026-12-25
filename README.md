☕ Smile Cafe POS System

An integrated Point-of-Sale (POS) and Cafe Management System built with Python (Flask) and SQLite. Designed to streamline order processing, automated inventory deduction, staff shift tracking, and real-time financial reporting for cafes and restaurants.

✨ Core Features


🛒 Point of Sale (POS) & Kitchen Display

• Intuitive order-taking interface with categorized menus and table management.
• Automatic calculation of service charges and taxes.
• Dedicated Kitchen Display System (kitchen_display.html) for real-time order routing.
• QR code menu generation (generate_qr.py) for contactless customer ordering.

📦 Automated Inventory Management

• Automatic ingredient deduction mapped to product recipes upon order confirmation.
• Low-stock alerts and detailed inventory consumption logs.

👥 Staff & Access Control

• Multi-level role-based access control (Admin, Cashier, Waiter).
• Employee shift tracking, attendance logging, and per-staff sales metrics.

📊 Financial Reporting & Remote Admin

• Daily, weekly, and monthly sales analytics with profit/expense tracking.
• Exportable financial reports (PDF/Excel) and mobile-friendly admin dashboard (mobile_app.html) for live monitoring.

🏗️ Technical Architecture

• Backend: Python 3.8+, Flask, SQLAlchemy
• Database: SQLite (configurable for MySQL/PostgreSQL)
• Frontend: HTML5, CSS3, JavaScript (Responsive Web & Mobile UI)
إظهار الرمز
تنزيل المخطّط البياني كملف SVG

🚀 Quick Start & Installation

1. Clone the repository:bash
git clone https://github.com/ahmedezzat-aejb/smile-cafe-pos.git
cd smile-cafe-pos
يُرجى استخدام الرمز البرمجي بحذر.
2. Create and activate a virtual environment:bash
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux / macOS:
source venv/bin/activate

3. Install dependencies:bash
pip install -r requirements.txt

4. Run the application:bash
python app.py


	• POS Interface: http://localhost:5000
	• Admin Dashboard: http://localhost:5000/admin

📄 License

This project is licensed under the MIT License - see the LICENSE file for details.