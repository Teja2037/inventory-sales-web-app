# Inventory Sales Web App

A web-based Inventory and Sales Management System built using HTML, CSS, and JavaScript. The application integrates with REST APIs to manage stock inventory, create sales transactions, track sales history, and display inventory data in real-time.


## Features

### Inventory Management

- Add new stock items
- Submit stock data to server
- View available inventory
- Refresh stock information
- Display product details including:
  - SKU
  - Product Name
  - Quantity
  - Price
  - Created Date
  - Updated Date

### Sales Management

- Create sales transactions
- Add multiple items to a sale
- Remove pending sale items
- View sales history
- View sale item details
- Customer information support
- Sales notes support

### API Integration

- REST API communication using Fetch API
- GET and POST requests
- Real-time inventory updates
- Real-time sales updates

### Error Handling

- Validation errors
- Network errors
- Method not allowed errors
- Stock conflict handling
- Server error handling
- Detailed API error display

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- Fetch API
- REST APIs


## Project Structure

```
inventory-sales-web-app/
│
├── stocks.html
├── sales.html
├── README.md
│
└── images/
    ├── stock-management.png
    ├── current-stock.png
    ├── sales-management.png
    ├── sales-current-stock.png
    ├── sales-history.png
    └── sale-item-details.png
```


## Getting Started

### Clone Repository

```bash
git clone https://github.com/Teja2037/inventory-sales-web-app.git
```


### Navigate to Project

```bash
cd inventory-sales-web-app
```

### Run Project

Open the HTML files directly in your browser:

```text
stocks.html
```

or

```text
sales.html
```

## API Endpoints Used

### Stock API

```http
GET /stock
POST /stock
```

### Sales API

```http
GET /sales
POST /sales
```


## Screenshots

### Stock Management

Manage inventory, add stock items, and monitor stock records.

![Stock Management](images/stock-management.png)


### Current Stock

View available inventory and stock quantities.

![Current Stock](images/current-stock.png)


### Sales Management

Create and manage sales transactions.

![Sales Management](images/sales-management.png)


### Sales Current Stock

Check available stock while creating sales orders.

![Sales Current Stock](images/sales-current-stock.png)


### Sales History

Track completed sales transactions and sales records.

![Sales History](images/sales-history.png)


### Sale Item Details

View detailed information about items included in a sale.

![Sale Item Details](images/sale-item-details.png)


Add Stock Form

Add new products to the inventory system.


## Learning Outcomes

This project demonstrates:

- REST API Integration
- JavaScript DOM Manipulation
- Form Validation
- Error Handling
- Dynamic Table Rendering
- Inventory Management Concepts
- Sales Transaction Processing


## Future Improvements

- Search and Filter Products
- Update Existing Stock
- Delete Stock Items
- Authentication System
- Dashboard Analytics
- Export Reports (PDF/Excel)
- Responsive Mobile Design
- Dark Mode Support


## Author

**Malla Venkata Varun Teja**

B.Tech in Computer Science and Engineering

Software Engineering Fresher seeking opportunities in the IT industry to apply and strengthen skills in web development, software engineering, and problem-solving.