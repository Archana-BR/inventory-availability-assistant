# inventory-availability-assistant
Smart inventory availability engine for rental and booking systems with real time filtering by date , category and delivery Zone.

It dynamically calculates product availablity based on rental booking dates, categories and delivery zones, a real time inventory tracking.

## 🚀 Features

- 📅 Date-based availability filtering
- 📦 Real-time inventory calculation
- 🎯 Category-based filtering (e.g., age groups or skills)
- 📍 Delivery zone support
- ⚡ Dynamic availability (no static stock errors)
- 🤖 Smart suggestions (optional AI-like logic)

---

## 🧩 Use Cases

- Toy rental platforms
- Event rental businesses
- Equipment booking systems
- E-commerce with time-based inventory

---

## 🏗️ How It Works

### 1. Inventory
Each product has:
- Total Quantity
- Category
- Current Status (occupied or pre-booked or free/Available)
  

### 2. Bookings
Bookings are stored with:
- Start Date
- End Date
- Delivery Zone

### 3. Availability Logic

Available Inventory =  
Total Quantity - Booked Quantity (for overlapping dates)

---

## 🔍 Date Overlap Logic

A booking is considered overlapping if: booking.start_date <= selected_end_date AND booking.end_date >= selected_date

## Tech Stack 
- Frontend : React
- BAckend : PHP
- DAtabase :MySQL

-Custimised version for website built in wix - used Velo By wix: Admins can use this.
 - Backend JS file
 - Frontend Filter UI (date category-skills and delivery zone)
 - Database wix CMS

---

## 🔮 Future Enhancements

- 📊 Admin dashboard analytics
- 🔔 Low stock alerts
- 💰 Dynamic pricing
- 📆 Calendar UI per product
- 🤖 AI-based recommendations

---

## 💡 Philosophy

Never store "available quantity" — always calculate it dynamically to ensure accuracy and avoid inconsistencies.

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork and improve the engine.

---

## 📜 License

Parklane Solutions
