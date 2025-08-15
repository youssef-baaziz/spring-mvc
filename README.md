
# 🛒 Spring Boot Product Management App

A modern, full-featured **Spring Boot + Thymeleaf** web application for seamless product management. Enjoy a beautiful UI, robust security, and a smooth developer experience.

---

## 🚀 Key Features

- 🔐 **Secure Login**: Role-based authentication (`USER` & `ADMIN`)
- 📦 **Product Management**: Effortlessly add, edit, delete, and list products
- 🔍 **Instant Search**: Find products by name in real time
- ✅ **Form Validation**: User-friendly error messages and validation
- 🌈 **Modern UI**: Responsive design with Thymeleaf layouts & Bootstrap 5
- 🛡️ **Spring Security**: CSRF protection and access control
- 🗄️ **Database Support**: Works with H2 (in-memory) and MySQL

---

## 📸 Screenshots

**Login Page**  
![Login](screenshots/login.png)

**Product List**  
![Product List](screenshots/list.png)

**Add Product**  
![Add Product](screenshots/add.png)

**Edit Product**  
![Edit Product](screenshots/edit.png)

**Search Product**  
![Search Product](screenshots/search.png)

**Access Denied**  
![Not Authorized](screenshots/access_denied.png)

---

## 🧰 Tech Stack

- **Java 21**
- **Spring Boot 3.4.5**
- Spring Web, Security, Data JPA, Validation
- Thymeleaf + Layout Dialect
- Bootstrap 5 (WebJars)
- H2 & MySQL
- Lombok

---

## ⚡ Getting Started

1. **Clone the repository:**
    ```bash
    git clone https://github.com/youssef-baaziz/spring-mvc.git
    cd spring-mvc
    ```
2. **Run the application:**
    ```bash
    mvn spring-boot:run
    ```
3. **Open in your browser:**  
   [http://localhost:8094](http://localhost:8094)

---

## 👤 Default Users

| Username | Password | Role  |
|----------|----------|-------|
| admin    | 1234     | ADMIN |
| user2    | 1234     | USER  |

## 📁 Folder Structure

```
src
├── main
│   ├── java/ma/enset/bdccspringensetmvc
│   │   ├── web          # Spring MVC Controllers
│   │   ├── entities     # JPA Entities
│   │   ├── repository   # JPA Repositories
│   │   └── security     # Spring Security config
│   └── resources/templates
│       ├── layout1.html
│       ├── products.html
│       ├── newProduct.html
│       ├── editProduct.html
│       ├── login.html
│       └── notAuthorized.html
```

## 📜 License

Free for educational use.
