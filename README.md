# Car Rental Portal

A PHP and MySQL web application for browsing vehicles and managing rental bookings. It includes a customer-facing site and an administration area for maintaining vehicles, bookings, and portal content.

## Technologies
- PHP with PDO and the PDO MySQL extension
- SQL (MySQL)
- HTML
- CSS
- JavaScript
- MySQL

## Features
- Browse, search, and view vehicle listings
- Check availability and manage customer bookings
- Customer registration, profile, booking history, and testimonials
- Administration pages for vehicles, brands, bookings, users, and testimonials
- Manage contact information, pages, subscriber records, and enquiries

## Requirements
- Apache with PHP
- MySQL
- PHP PDO and PDO MySQL extensions

XAMPP, WAMP, or an equivalent local PHP/MySQL stack can provide these services.

## Installation
1. Copy the `carrental/` directory into your web server's document root.
2. Create a MySQL database named `carrental`.
3. Import [`SQL File/carrental.sql`](SQL%20File/carrental.sql) into that database.
4. Configure the database settings in:
   - `carrental/includes/config.php`
   - `carrental/admin/includes/config.php`
5. Open `http://localhost/carrental/` in a browser. The administration area is at `http://localhost/carrental/admin/`.

Use local development credentials in the configuration files. Do not commit production database credentials or real customer data.