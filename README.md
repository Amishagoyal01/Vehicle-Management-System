# 🚗 Vehicle Management System (OOP Project)

## 📌 Project Overview
The **Vehicle Management System** is a Python-based **Object-Oriented Programming (OOP)** project designed to manage multiple vehicle types used in a transportation company.

The system is built using an **abstract base class** to define common behavior for all vehicles while allowing each vehicle type to implement its own specific functionality.

This project strongly demonstrates **real-world OOP design**, making it suitable for **academic submission, interviews, and GitHub portfolios**.

---

## 🎯 Project Objectives
✅ Design a reusable and scalable class hierarchy  
✅ Enforce method implementation using abstraction  
✅ Protect data using encapsulation  
✅ Demonstrate polymorphism through a common interface  

---

## 🛠️ Technologies Used

### 🐍 Python 3
- Primary programming language used to develop the system
- Supports Object-Oriented Programming concepts

### 📦 abc Module (Abstract Base Classes)
- Used to implement abstraction
- `Vehicle` class inherits from `ABC`
- `@abstractmethod` ensures mandatory method implementation

### 🧪 Property Decorators (`@property`)
- Used for controlled access to private attributes
- Helps achieve encapsulation

### 🧠 Object-Oriented Programming (OOP)
- Abstraction  
- Inheritance  
- Encapsulation  
- Polymorphism  

---

## 🧠 OOP Concepts Implemented

### 🔒 Abstraction
Implemented using `ABC` and `@abstractmethod` to define a common interface.

### 🧬 Inheritance
`Car`, `Truck`, and `Motorcycle` inherit from the base `Vehicle` class.

### 🔐 Encapsulation
Private attributes (`__variable`) accessed using getters and setters.

### 🔄 Polymorphism
Same method behaves differently for different vehicle types.

---

## 🏗️ Complete Class Structure

### 🚘 Abstract Base Class: `Vehicle`
**Attributes:**
- `__brand`
- `__model`

**Abstract Methods:**
- `start_engine()`
- `stop_engine()`
- `calculate_fuel_efficiency()`
- `get_details()`

**Properties:**
- `brand`
- `model`

---

### 🚗 Class: `Car`
- Inherits from `Vehicle`
- Additional attribute: `__number_of_doors`
- Fuel efficiency: 25 MPG

---

### 🚚 Class: `Truck`
- Inherits from `Vehicle`
- Additional attribute: `__payload_capacity`
- Fuel efficiency depends on payload

---

### 🏍️ Class: `Motorcycle`
- Inherits from `Vehicle`
- Additional attribute: `__has_sidecar`
- Fuel efficiency: 50 MPG

---

## 🔄 Polymorphism in Action

```python
vehicles = [car, truck, motorcycle]

for vehicle in vehicles:
    print(vehicle.start_engine())
    print(vehicle.calculate_fuel_efficiency())
    print(vehicle.get_details())
    print(vehicle.stop_engine())
