# 📘 JOOAL Developer Documentation

**Version:** v1.0.0  
**Author:** Favour Adjenuvurhe  
**Framework:** JOOAL — *Just One Optimized Abstraction Language*

---

## 1. What is JOOAL?

**JOOAL** is a lightweight, opinionated PHP web framework designed to help developers build clean, structured web applications with minimal complexity.

It focuses on:
- Clarity over magic
- Simplicity over ceremony
- Ownership over abstraction overload

JOOAL is **PHP-first**, **cPanel-friendly**, and built for **real-world hosting**.

---

## 2. Requirements

- PHP **8.0+**
- Apache with `mod_rewrite`
- MySQL (optional)
- Shared hosting / VPS / cPanel supported

---

## 3. Project Structure

```text
jooal-work/
├─ app/
│   ├─ output/
│   ├─ Views/
│   └─ database/
├─ routes/
│   └─ web.php
├─ public/
│   └─ assets/
├─ jooal/
│   ├─ Router.php
│   ├─ Compiler.php
│   └─ Database.php
├─ config/
│   └─ .jooal
├─ index.php
├─ .htaccess
```

---

## 4. Entry Point

`index.php` boots the framework and dispatches all requests.

---

## 5. Routing

Routes are defined in `routes/web.php`.

```php
$router->get('/', 'Home@index');
```

---

## 6. Controllers

Controllers live in `/app/output`.

---

## 7. Views (.jol Templates)

Views use the `.jol` extension and support variable interpolation:

```html
{{ variable }}
```

All output is escaped for security.

---

## 8. Database Configuration

Database credentials are stored in `config/.jooal`.

---

## 9. Database Layer

Database logic lives in `/app/database`.

---

## 10. Assets

CSS and JS files live in `/public/assets`.

---

## 11. Security Guidelines

- Disable error display in production
- Block `.jooal` via `.htaccess`
- Use prepared SQL statements

---

## 12. Philosophy

JOOAL follows three core principles:

1. Just One Way
2. Explicit Structure
3. Developer Ownership

---

## 13. Roadmap

- Middleware
- Authentication
- ORM
- CLI
- API support

---

## 14. Credits

**Founder & Developer:**  
Favour Adjenuvurhe  
https://jooal.co  
@belikejooal
