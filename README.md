Gtex Knitwear Limited - ERP & CMS System
A complete enterprise-level Laravel application featuring a dynamic frontend website, a full-fledged CMS for non-technical management, and an ERP system handling Finance, HR, Payroll, Supply Chain, and Production.

Technology Stack
Backend: PHP Laravel 10.x
Frontend: HTML5, CSS3, JavaScript (Vanilla JS, Bootstrap 5)
Database: MySQL
Architecture: Laravel MVC
Installation Guide
Upload Files: Upload all project files to your server's public_html or desired directory.
Set Permissions: Ensure storage and bootstrap/cache directories have 775 permissions.
Configure Environment: Copy .env.example to .env if not done automatically.
Run Installer: Visit http://yourdomain.com/install.
Database Setup: Enter your MySQL database credentials (Host, Name, Username, Password).
Admin Account: Create your Super Admin account.
Install: Click "Install System". The system will automatically run migrations, seed default data, and configure the application.
Login: Access the admin panel at http://yourdomain.com/admin/login.
cPanel Deployment Instructions
Zip the project files and upload them to the public_html directory via cPanel File Manager.
Extract the zip file.
Move all files from the public folder inside the project to the root public_html folder.
Edit index.php in public_html:
Change require __DIR__.'/../vendor/autoload.php'; to require __DIR__.'/vendor/autoload.php';
Change $app = require_once __DIR__.'/../bootstrap/app.php'; to $app = require_once __DIR__.'/bootstrap/app.php';
Visit http://yourdomain.com/install to configure the database and create the admin account.
Features
Frontend Website
Dynamic Hero Slider (Image/Video)
Product Catalog with Categories (Menswear, Womenswear, Kidswear)
Factory Capacity Showcase with Animated Counters
Sustainability Page
Contact Page with Google Maps and Form
Dynamic Menus and Footer managed from Admin
Admin CMS
Manage Sliders, Pages, Menus, Products, Categories, and Team Members.
Media Library for uploading and managing files.
Dynamic Theme Settings (Change primary, secondary, accent, button, background colors).
SEO Management for meta tags.
User Management with Role-Based Access Control (RBAC).
ERP System
Finance: Track Income/Expense, Generate PDF Reports.
HR: Manage Employees, Departments, Attendance.
Payroll: Calculate Net Salary (Basic + Bonus + Overtime - Deductions), Generate PDF Payslips.
Supply Chain: Manage Suppliers, Purchase Orders, Inventory with Low Stock Alerts.
Production: Track Production Lines, Daily Output, and Quality Checks (QC).