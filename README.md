# 🧾 BillFlow — Auto Bill Send Mail System

Automated invoice management system with a Django + Celery backend and a lightweight HTML/CSS/JS frontend. BillFlow handles invoice creation, PDF generation, and scheduled email delivery — with retry logic for failed sends and a full activity log.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Django](https://img.shields.io/badge/Django-4.2-green)
![Celery](https://img.shields.io/badge/Celery-5-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## ✨ Features

- 📋 **Invoice management** — create, filter, preview, and track invoices (draft / pending / paid / overdue)
- 👥 **Customer records** with billing history
- 📄 **PDF generation** via WeasyPrint, styled invoice template
- 📧 **Automated email delivery** with Celery — overdue invoices and payment reminders sent on a schedule
- 🔁 **Retry logic** for failed email deliveries (up to 3 attempts)
- 📊 **Reports dashboard** — revenue charts, donut chart, summary table
- 🗂️ **Mail logs** — full delivery history with status tracking

---

## 📸 Screenshots

**Dashboard**
![Dashboard](./screenshots/dashboard.png)

**Invoices**
![Invoices](./screenshots/invoices.png)

**Customers**
![Customers](./screenshots/customers.png)

**Reports**
![Reports](./screenshots/reports.png)

**Mail Logs**
![Mail Logs](./screenshots/mail-logs.png)

**Settings**
![Settings](./screenshots/settings.png)

---

## 📁 Project Structure
billflow/
├── frontend/               # HTML/CSS/JS UI (open directly in browser)
│   ├── index.html          # Home / dashboard
│   ├── invoices.html       # Invoice list, filters, preview modal, send mail
│   ├── customers.html      # Customer grid + detail modal
│   ├── reports.html        # Revenue charts, donut chart, summary table
│   ├── mail-logs.html      # Mail delivery logs + scheduler control
│   ├── settings.html       # SMTP config, scheduler, company, notifications
│   ├── css/style.css       # Shared theme
│   └── js/data.js          # Shared invoice/customer data + helpers
│
└── backend/                 # Django + Celery + SMTP + PDF
├── billing/
│   ├── models.py         # Customer, Invoice, InvoiceItem, MailLog
│   ├── views.py          # REST API: CRUD + send email + download PDF
│   ├── tasks.py          # Celery tasks: send email, cron auto-send, retry
│   └── pdf_generator.py  # WeasyPrint PDF with styled invoice template
├── settings.py           # Django + Celery Beat schedule + SMTP config
├── celery.py             # Celery app setup
├── urls.py               # All URL routes
├── requirements.txt      # Python packages
└── .env.example           # Environment variables template

---

## 🖥️ Frontend — Run Immediately (No install needed)

1. Open the `frontend/` folder
2. Double-click `index.html` to open in your browser
3. Navigate using the sidebar:
   - **Home** → Dashboard with stats, activity, revenue chart
   - **Invoices** → Table with filters, preview modal, Send Mail button
   - **Customers** → Customer cards, click to view details
   - **Reports** → Bar chart, donut chart, summary table
   - **Mail Logs** → Delivery status, retry failed, trigger scheduler
   - **Settings** → SMTP config, Celery schedule, company info

---

## ⚙️ Backend Setup (Django + Celery)

### 1. Install Python packages
```bash
cd backend
pip install -r requirements.txt
```

### 2. Set up environment variables
```bash
cp .env.example .env
# Edit .env with your actual SMTP credentials and secret key
```

### 3. Run Django migrations
```bash
python manage.py migrate
python manage.py createsuperuser
```

### 4. Install and start Redis (required for Celery)
```bash
# macOS
brew install redis && brew services start redis

# Ubuntu / Debian
sudo apt install redis-server && sudo systemctl start redis

# Windows — use WSL or Docker
docker run -d -p 6379:6379 redis
```

### 5. Start the Django server
```bash
python manage.py runserver
# Open: http://localhost:8000
```

### 6. Start the Celery worker (new terminal)
```bash
celery -A backend worker --loglevel=info
```

### 7. Start Celery Beat scheduler (new terminal)
```bash
celery -A backend beat --loglevel=info
```

---

## 📧 Gmail SMTP Setup

1. Go to Google Account → Security → 2-Step Verification (enable it)
2. Go to App Passwords → Create a new App Password
3. Copy the 16-character password
4. In `.env`:
EMAIL_HOST_USER=your@gmail.com
EMAIL_HOST_PASSWORD=abcd efgh ijkl mnop   # paste app password here

---

## 📮 API Endpoints

| Method | URL                          | Description              |
|--------|------------------------------|---------------------------|
| GET    | `/api/invoices/`             | List all invoices         |
| POST   | `/api/invoices/`             | Create new invoice        |
| GET    | `/api/invoices/INV-001/`     | Get invoice detail        |
| PATCH  | `/api/invoices/INV-001/`     | Update invoice status     |
| DELETE | `/api/invoices/INV-001/`     | Delete invoice            |
| POST   | `/api/invoices/INV-001/send/`| Queue email send (Celery) |
| GET    | `/api/invoices/INV-001/pdf/` | Download PDF              |
| GET    | `/api/customers/`            | List customers            |
| POST   | `/api/customers/`            | Add new customer          |
| GET    | `/api/mail-logs/`            | All mail delivery logs    |

---

## ⏰ Celery Cron Schedule

| Task                       | Schedule       | What it does                       |
|-----------------------------|----------------|-------------------------------------|
| `auto_send_overdue_invoices`| Daily 9:00 AM  | Emails all overdue invoices         |
| `send_payment_reminders`    | Daily 10:00 AM | Reminder 3 days before due date     |
| `retry_failed_emails`       | Every 2 hours  | Retries failed deliveries (max 3x)  |

---

## 🛠️ Tech Stack

| Layer      | Technology                       |
|------------|-----------------------------------|
| Frontend   | HTML5, CSS3, Vanilla JS           |
| Styling    | Custom CSS (DM Sans + Syne)       |
| Icons      | Tabler Icons (CDN)                |
| Backend    | Django 4.2 + Python               |
| Task Queue | Celery 5 + Redis                  |
| Scheduler  | Celery Beat (crontab)             |
| Email      | Django SMTP + Gmail App Password  |
| PDF        | WeasyPrint                        |
| Database   | SQLite (dev) / PostgreSQL (prod)  |

---

## 🚀 Roadmap / Ideas

- [ ] User authentication & multi-user support
- [ ] Payment gateway integration (Razorpay / Stripe)
- [ ] Export reports to CSV/Excel
- [ ] Dark/light theme toggle

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome. Feel free to open an issue or submit a pull request.

## 📄 License

This project is licensed under the MIT License.

## 👩‍💻 Authors

**Rutuja Chavan**
GitHub: [@Rutujachavan234](https://github.com/Rutujachavan234)

**Vaishnavi**
GitHub: [@Vai-shu3104](https://github.com/Vai-shu3104)
