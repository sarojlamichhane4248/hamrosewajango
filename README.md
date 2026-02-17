# Hamro Sewa

**Connecting You with Local Shops Near You**

**Hamro Sewa** is an online platform that helps you discover and support local businesses in your area. Browse products and services, compare prices, and order online if delivery is available, or visit the shop directly to make your purchase.

## Features

* Discover nearby shops and local businesses
* Browse products and services with prices
* Online ordering for shops that support delivery
* Compare shops to find the best deals
* Admin dashboard for business management

## Getting Started

> ⚠️ This project is in active development and currently in an early stage. Use for testing, learning, or contributing.

### Prerequisites

* Python 3.x
* `virtualenv` for isolated environments

### Setup Instructions

1. **Create and activate a virtual environment:**

```bash
> virtualenv venv
> source venv/bin/activate
```

2. **Clone the repository:**

```bash
> git clone https://github.com/sarojlamichhane4248/hamrosewadjango .
```

3. **Install dependencies:**

```bash
> pip install -Ur requirements/local.txt
```

4. **Setup the database:**

```bash
> python manage.py makemigrations
> python manage.py migrate
> python manage.py loaddata accounts/fixtures/initial.json
```

5. **Create a superuser (optional for admin access):**

```bash
> python manage.py createsuperuser
```

6. **Run the development server:**

```bash
> python manage.py runserver
```

Visit [http://localhost:8000](http://localhost:8000) to access the app.
Admin access is available at [http://localhost:8000/admin](http://localhost:8000/admin) with:

* **Username:** [admin@hamrosewademo.com](mailto:admin@hamrosewademo.com)
* **Password:** hamrosewa123

7. **Run with Foreman (optional):**

```bash
> foreman start
```

## Contributing

Contributions, issues, and feature requests are welcome! Please feel free to fork the repository and submit a pull request.