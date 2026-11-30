# 🏥 MedXpert — Healthcare Made Accessible

**A comprehensive healthcare platform built for Bangladesh.**

MedXpert is a web-based healthcare management platform designed to make essential healthcare services more accessible and convenient. It connects patients with doctors, helps people find blood donors, simplifies medicine ordering, and provides access to ambulance services through a single platform.

Built with PHP, MySQL/MariaDB, JavaScript, and CSS, MedXpert focuses on usability, security, privacy, and reliable healthcare service management.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Admin Account Setup](#-admin-account-setup)
- [Database Migration](#-database-migration)
- [Security and Privacy](#-security-and-privacy)
- [Email Configuration](#-email-configuration)
- [Authentication and Sessions](#-authentication-and-sessions)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Production Checklist](#-production-checklist)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

MedXpert brings multiple healthcare services together in one platform.

The platform provides:

- Doctor discovery and appointment booking.
- Blood donor discovery and blood donation support.
- Online medicine ordering.
- Prescription-based medicine purchasing.
- Ambulance request management.
- Patient accounts and healthcare notifications.
- Administrative management and monitoring.

The platform includes both public-facing pages and authenticated patient and administrator interfaces.

## ✨ Key Features

### 🩺 Doctor Appointment Management
- Browse available doctors and their specialties.
- View doctor ratings, hospitals, and profiles.
- Check doctor availability and working schedules.
- Book appointments using available time slots.
- Cancel eligible future appointments.
- Prevent double bookings through server-side validation.

### 🩸 Blood Donor Discovery
- Find blood donors through the platform.
- Access blood donation-related services.

### 💊 Online Pharmacy
- Browse available medicines.
- Add multiple medicines to a shopping cart.
- Place medicine orders.
- Upload prescriptions for medicines that require them.
- Track order progress.

### 🚑 Ambulance Services
- Submit ambulance service requests.
- Manage ambulance requests through the platform.

### 🔔 Notification System
- Receive notifications about appointments, orders, and service updates.
- View notifications through the navigation menu.

### 🌐 Bilingual Interface
- English and Bangla language support.
- Language switching from the navigation menu and login page.
- Translated navigation, dashboard, orders, appointments, notifications, profile, and login interfaces.

### 👤 User Account Management
- User registration and login.
- Email verification.
- Password reset functionality.
- Profile management.
- Login session management.
- Personal data export and account deletion.

### 🛠️ Admin Dashboard
- Manage platform users and healthcare services.
- Manage doctor schedules.
- Monitor appointments and medicine orders.
- View order and appointment analytics.
- Access audit logs.
- Review prescription access records.
- Manage email delivery testing.

### 🔐 Production-Ready Capabilities
- Audit logging.
- Privacy consent management.
- Secure authentication sessions.
- Login rate limiting.
- CSRF protection.
- Security headers.
- Database-backed notifications.
- Automated pre-deployment checks.

---

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| PHP 8.1+ | Backend development |
| MySQL / MariaDB | Database management |
| HTML5 | Page structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Client-side functionality |
| Apache / Nginx | Web server |
| Git & GitHub | Version control and collaboration |

---

## 📂 Project Structure

```text
MedXpert/
│
├── admin/                 # Administrative dashboard
├── api/                   # JSON API endpoints
├── assets/
│   ├── css/               # Stylesheets
│   └── js/                # JavaScript files
│
├── config/
│   ├── bootstrap.php      # Application initialization
│   ├── public_layout.php  # Public website layout
│   └── site.php           # Site configuration
│
├── docs/                  # Documentation and deployment guide
├── lang/
│   └── bn.php             # Bangla translations
│
├── migrations/            # Database migration scripts
├── scripts/               # Backup, restore and preflight tools
├── src/                   # Core business logic
├── tests/                 # Automated tests
├── uploads/               # User-uploaded files
│
├── database.sql           # Database schema and seed data
├── index.php              # Application homepage
├── login.php              # Login and registration
├── doctors.php            # Doctor discovery
├── services.php           # Healthcare services
├── pharmacy.php           # Medicine services
├── blood.php              # Blood donor services
├── ambulance.php          # Ambulance services
├── health.php             # Uptime monitoring endpoint
└── README.md              # Project documentation
```

---

## 🚀 Getting Started

Follow these instructions to run MedXpert locally.

### Prerequisites

Make sure you have installed:

- PHP 8.1 or higher.
- MySQL or MariaDB.
- Apache or Nginx.
- Git.
- A modern web browser.

For Windows development, you can use XAMPP.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/MedXpert.git
```

Navigate into the project directory:

```bash
cd MedXpert
```

### 2. Create the Database

Create a database named:

```sql
CREATE DATABASE medxpert;
```

Import the database schema and seed data:

```bash
mysql -u root -p medxpert < database.sql
```

Alternatively, import `database.sql` through phpMyAdmin.

### 3. Configure the Application

Copy the example configuration:

```bash
cp config/config.example.php config/config.local.php
```

On Windows Command Prompt:

```cmd
copy config\config.example.php config\config.local.php
```

Open `config/config.local.php` and configure your database credentials:

- Database host.
- Database username.
- Database password.
- Database name.
- Database port.

You can alternatively configure the database through environment variables:

```env
MX_DB_HOST=127.0.0.1
MX_DB_USER=root
MX_DB_PASS=your_password
MX_DB_NAME=medxpert
MX_DB_PORT=3306
```

**Important:** Never commit `config/config.local.php` to GitHub. It is already excluded through `.gitignore`.

### 4. Configure File Permissions

Make sure the web server can write to:

```text
uploads/
```

The application also needs the appropriate permissions for its log directory.

### 5. Start the Application

Configure your Apache or Nginx virtual host to point to the project root.

For a quick local PHP development server, you can run:

```bash
php -S localhost:8000
```

Then visit:

http://localhost:8000

**Note:** PHP's built-in development server is intended for local development, not production hosting.

---

## 🔑 Admin Account Setup

The default administrator email is:

```text
admin@medxpert.com
```

The seed administrator password is not published.

Generate a secure password hash:

```bash
php -r "echo password_hash('YourNewPassword', PASSWORD_DEFAULT);"
```

Update the administrator's password hash in the `users` database table.

The seeded users `john` and `sarah` cannot log in. Register new accounts to test the patient functionality.

---

## 🗄️ Database Migration

If you are upgrading an existing database, run the migration files in the following order:

| Migration | Description |
|---|---|
| 001 | Adds doctor verification |
| 002 | Fixes HTML entity encoding in saved names |
| 003 | Adds login attempt tracking |
| 004 | Adds schedules, prescriptions, notifications, tokens, and order tracking |
| 005 | Adds audit logging and consent records |
| 006 | Adds cookie-based authentication sessions |

Migration files:

```text
migrations/
├── 001_add_doctor_verified.sql
├── 002_decode_html_entities.sql
├── 003_login_attempts.sql
├── 004_phase4_features.sql
├── 005_phase5_production.sql
└── 006_auth_sessions.sql
```

**Always back up your existing database before applying migrations.**

---

## 🔒 Security and Privacy

MedXpert implements several security measures to protect application data and user accounts.

| Security Feature | Implementation |
|---|---|
| SQL Injection Protection | Prepared statements |
| CSRF Protection | Tokens on forms and state-changing requests |
| Password Security | PHP password hashing |
| Login Protection | Email and IP-based rate limiting |
| Session Security | Secure random authentication tokens |
| Cookie Security | HttpOnly and SameSite cookies |
| File Upload Protection | JPG, PNG, and WebP; maximum 2 MB |
| File Naming | Randomized filenames |
| Error Handling | Server-side error logging |
| Security Headers | CSP and HSTS on HTTPS |
| Privacy | Consent records, data export, and account deletion |

Additional protections:

- Logout and delete operations use POST requests only.
- Session IDs are regenerated during login.
- Passwords must contain between 8 and 72 characters.
- Uploaded scripts cannot execute inside the uploads directory.
- Prescription photos are accessible only to the relevant patient and administrators through the authorized application flow.
- Administrative actions are recorded in the audit log.

---

## 📧 Email Configuration

MedXpert supports multiple email delivery modes.

Configure `mail_mode` in:

```text
config/config.local.php
```

Available modes:

| Mode | Description |
|---|---|
| `log` | Writes emails to `logs/mail.log` |
| `mail` | Sends emails using PHP `mail()` |
| `smtp` | Sends emails through an SMTP server |
| `off` | Disables email delivery |

For local development, use:

```php
'mail_mode' => 'log',
```

For production SMTP configuration, set the appropriate `smtp_*` settings.

Also configure:

- `app_url`
- `mail_from`

The application uses the configured `app_url` for email links instead of trusting the incoming request host.

Email notifications support:

- Password reset.
- Email confirmation.
- Appointment bookings.
- Medicine orders.
- Order status changes.
- Ambulance requests.

Use the Email Test page in the admin sidebar to verify your email configuration.

---

## 🔐 Authentication and Sessions

MedXpert uses database-backed authentication sessions.

The authentication cookie is:

```text
mx_auth
```

On HTTPS, the application uses:

```text
__Host-mx_auth
```

The database stores only a SHA-256 hash of the authentication token.

### Session Expiration

| Session Type | Expiration |
|---|---|
| Normal login | 2 hours of inactivity |
| Normal login maximum | 24 hours |
| Keep me logged in | 30 days |

Additional session features:

- Logout immediately invalidates the session.
- Password changes and resets invalidate existing sessions.
- Password changes retain only the current device.
- Users can review active devices from their profile.
- Users can terminate individual sessions or all other sessions.
- Each account supports a maximum of 10 sessions.

For an existing database, run:

```text
migrations/006_auth_sessions.sql
```

Until this migration is applied, the application continues to support PHP sessions.

Implementation:

```text
src/auth_session.php
```

---

## 🧪 Testing

MedXpert includes automated tests for important application functionality.

### Test Requirements

Create a separate empty test database.

Import:

```text
database.sql
```

Run the test suite:

```bash
MX_DB_HOST=127.0.0.1 \
MX_DB_USER=root \
MX_DB_PASS=secret \
MX_DB_NAME=medxpert_test \
php tests/run.php
```

On Windows PowerShell:

```powershell
$env:MX_DB_HOST="127.0.0.1"
$env:MX_DB_USER="root"
$env:MX_DB_PASS="secret"
$env:MX_DB_NAME="medxpert_test"

php tests/run.php
```

Unit tests can run without a database connection. Database-dependent tests are skipped when no database connection is available.

The project also uses GitHub Actions to execute tests automatically on every push.

Workflow configuration:

```text
.github/workflows/ci.yml
```

**Never run tests against your production database.**

---

## 🚀 Deployment

Before deploying MedXpert to a production server, read:

```text
docs/DEPLOY.md
```

The deployment guide covers:

- Hosting configuration.
- HTTPS setup.
- SMTP email configuration.
- Database backups.
- Monitoring.
- Production environment configuration.
- Launch procedures.

Run the preflight check before making the application publicly available:

```bash
php scripts/preflight.php
```

Health monitoring endpoint:

```text
health.php
```

---

## ✅ Production Checklist

Before going live, verify the following:

- [ ] HTTPS is enabled.
- [ ] Production database credentials are configured.
- [ ] Database user has access only to the required database.
- [ ] `config/` is protected from public access.
- [ ] `migrations/` is protected from public access.
- [ ] Upload directory permissions are configured.
- [ ] SMTP delivery has been tested.
- [ ] Database backup and restoration have been tested.
- [ ] Security configuration has been reviewed.
- [ ] Privacy policy and terms have received appropriate legal review.
- [ ] Automated tests pass.
- [ ] Preflight checks pass.

For Nginx deployments, configure access restrictions equivalent to the Apache `.htaccess` protections.

---

## 🤝 Contributing

Contributions from developers are welcome!

Whether you are fixing a bug, improving documentation, enhancing the user interface, or implementing a new healthcare feature, your contributions can help improve MedXpert.

### Contribution Workflow

**1. Fork the repository**

Create your own copy of the MedXpert repository on GitHub.

**2. Clone your fork**

```bash
git clone https://github.com/YOUR-USERNAME/MedXpert.git
cd MedXpert
```

**3. Create a feature branch**

```bash
git checkout -b feature/your-feature-name
```

**4. Make your changes**

Follow the existing project structure and coding conventions.

Keep business logic inside `src/` so it can be tested independently.

**5. Run the tests**

```bash
php tests/run.php
```

Use a separate test database for database-dependent tests.

**6. Commit your changes**

```bash
git add .
git commit -m "Add: describe your changes"
```

**7. Push your branch**

```bash
git push origin feature/your-feature-name
```

**8. Open a Pull Request**

Submit a pull request against the original repository and clearly explain:

- What you changed.
- Why the change is needed.
- How you tested it.
- Any relevant screenshots for UI changes.

### Contribution Guidelines

- Follow the existing coding style.
- Keep changes focused and easy to review.
- Do not commit credentials, secrets, or local configuration files.
- Add tests for new business rules.
- Validate all user input on the server.
- Preserve existing security and privacy protections.
- Discuss major feature changes before implementation.

---

## 📜 License

Add your project's chosen open-source license here.

If no license has been selected, the project should not be described as open source until a license is added.

---

## ❤️ Acknowledgements

MedXpert is built with the goal of making healthcare services more accessible through technology.

**Better access. Better connections. Better healthcare.**

⭐ If you find this project useful, consider giving the repository a star and sharing it with other developers.

**MedXpert — Healthcare Made Accessible.**