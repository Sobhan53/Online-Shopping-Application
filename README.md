# Online Shopping System (Advanced Java)

This project is a fully functional **Online Shopping System** built using **Java Servlets, JSP, JDBC, and MySQL**, following the **MVC architecture**.  
It allows users to browse products, manage their cart, place orders, and perform secure login/signup.  
Admins can manage products, orders, and users with complete CRUD operations.

---

## 📌 Features

### 👤 User Features
- User registration & login  
- Browse and search products  
- Add to cart, update quantity, remove items  
- Place orders  
- View order history  
- Change password, mobile number, and personal details  
- Forgot password functionality  
- Message admin for queries  

### 🛠 Admin Features
- Admin login  
- Add, edit, delete products  
- View all orders, cancel orders, update order status  
- View user messages  
- Admin dashboard  

---

## 🏗 Technologies Used
- **Java (JSP + Servlets)**  
- **JDBC**  
- **MySQL**  
- **HTML, CSS, Bootstrap**  
- **Tomcat Server**  
- **MVC Design Pattern**  

---

## 📂 Project Structure

```
src/main/webapp/
├── admin/               -> All admin JSP pages
├── css/                 -> CSS files for styling
├── WEB-INF/
│   ├── lib/             -> JDBC driver (mysql-connector)
│   └── web.xml          -> Servlet configuration
├── about.jsp
├── home.jsp
├── signup.jsp
├── login.jsp
├── error.jsp
├── myCart.jsp
├── myOrders.jsp
└── other user JSP pages
```

---

## ⚙ Database
The project uses MySQL.  
Create the database and required tables using:

```
src/main/webapp/WEB-INF/table/create_table.jsp
```

---

## 🚀 How to Run
1. Install **Apache Tomcat (9 or 10)**  
2. Import project in **VS Code** or **Eclipse**  
3. Add MySQL Connector JAR in `WEB-INF/lib/`  
4. Update database credentials in:

```
src/main/java/project/ConnectionProvider.java
```

5. Run project on Tomcat  
6. Open in browser:  
   ```
   http://localhost:8080/YourProjectName/
   ```

---

## 🧪 Demo Pages
- `home.jsp` – Homepage  
- `login.jsp` – User Login  
- `signup.jsp` – User Register  
- `admin/adminHome.jsp` – Admin Dashboard  
- `myCart.jsp` – User Cart  
- `myOrders.jsp` – Orders Page  
- `error.jsp` – Custom Error Page  

---

## 📧 Contact
For help or queries:  
**Developer:** Sobhan Nayak  

---
