<div align="center">

<!-- Project Icon / Logo (replace the path below if you move or update your icon) -->
<img src="src/core/static/images/logo.PNG" alt="Electron Store Logo" width="140" />

# Electron Store — متجر إلكترون

**An Arabic-first Django e-commerce platform for electronic components, Arduino kits, sensors, and curated bundles — featuring session-based cart management, automated ImgBB image hosting, and direct WhatsApp checkout.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-4.2-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Language](https://img.shields.io/badge/UI-Arabic%20(RTL)-orange)](#-features)

</div>

---

## 📖 Overview

**Electron Store (متجر إلكترون)** is a full-stack web storefront built with **Django** for selling electronics components (microcontrollers, Arduino boards, sensors, cables, and accessories) as well as ready-to-use starter kits (*حقائب الكترونية جاهزة*).

Designed specifically for a fast, frictionless shopping experience without requiring user accounts or online payment gateways, customers can browse categories, search across products and kits, manage a session-backed shopping cart with live AJAX updates, and submit their final order directly via **WhatsApp** with a single click.

---

## ✨ Features

### 🛒 Storefront & Shopping Experience
- **Guest Session-Based Cart**: Visitors can add individual products or bundled packages to their cart immediately without logging in, persisted via Django sessions (`Cart` & `CartItem`).
- **Real-Time AJAX Cart Operations**: Asynchronous Fetch API endpoints add items, update quantities, remove items, and refresh the navbar cart counter without reloading the page.
- **One-Click WhatsApp Checkout**: Compiles the customer's cart items and quantities into a formatted order message—wrapped with customizable header and footer text from the database—and opens a pre-filled WhatsApp chat (`wa.me`).
- **Curated Packages (*حقائب الكترونية جاهزة*)**: Supports multi-product bundles (`Package`) linked via a many-to-many relationship to individual `Product` items.
- **Instant Search**: Searches across both products (`ProName`, `ProDesc`) and packages (`PkName`, `PkDesc`), falling back to popular items so results always remain helpful.

### 📊 Discovery & Engagement
- **Popularity Tracking**: Automatically increments click counters (`ProClicks`, `PkClicks`) whenever items are added to the cart, powering the homepage showcase and **Popular Items** page.
- **Dedicated Discovery Pages**: Built-in views for **New Arrivals** (`/new-items/`), **Popular Items** (`/populer-items/`), **Electronic Packages** (`/packages/`), and **Category Pages** (`/category/<id>/`).
- **Customer Reviews**: Displays verified/featured testimonials (`Customer_review` where `CrShow=True`) with customer photos, names, and job titles on the homepage.

### 🛠️ Admin & Media Automation
- **Customized Arabic Django Admin**: Localized admin interface (`ادارة موقع الكتورن`) for managing products, packages, categories, customer reviews, page banners (`Additional`), and WhatsApp message templates (`Message`).
- **Automatic ImgBB Image Hosting**: Uploading images for products, packages, categories, or page banners automatically Base64-encodes and uploads them to the **ImgBB API**, stores the hosted URL, and cleans up the local file to minimize server disk usage.
- **Arabic Localization**: Configured with `LANGUAGE_CODE = 'ar'` and `LocaleMiddleware` with full Arabic templates and storefront copy.

---

## 📸 Screenshots

> *Add your project screenshots inside a `docs/screenshots/` folder (or update the paths/URLs below) to showcase the storefront.*

| Home Page & Hero Section | Categories & Product Grid |
| :---: | :---: |
| ![Home Page](docs/screenshots/home.svg) | ![Categories & Products](docs/screenshots/products.svg) |

| Search Page | Shopping Cart & WhatsApp Checkout |
| :---: | :---: |
| ![Search Page](docs/screenshots/search.svg) | ![Cart Page](docs/screenshots/cart.svg) |

| Arabic Django Admin Dashboard |
| :---: |
| ![Admin Panel](docs/screenshots/admin.svg) |

---

## 🛠️ Tech Stack

- **Backend**: Python, Django 4.2
- **Database**: MySQL (`django.db.backends.mysql`)
- **Frontend**: HTML5, CSS3, Vanilla JavaScript (Fetch API), jQuery
- **External Services**: ImgBB Image Upload API, WhatsApp `wa.me` Deep Linking
- **Configuration & Media**: `python-dotenv`, `Pillow`, `requests`

---

## 📁 Project Structure

```text
Electron-Store/
├── README.md
├── requirements.txt
└── src/
    ├── manage.py
    ├── project/
    │   ├── __init__.py
    │   ├── asgi.py
    │   ├── settings.py          # Environment, MySQL, i18n (ar), static/media & ImgBB config
    │   ├── urls.py              # Root URL routing (admin + core app)
    │   └── wsgi.py
    └── core/
        ├── admin.py             # Customized Arabic Django Admin registrations
        ├── apps.py
        ├── models.py            # Product, Package, Category, Cart, CartItem, Customer_review, Additional, Message
        ├── urls.py              # Storefront & AJAX cart endpoints
        ├── views.py             # Views for pages, search, and JSON cart API
        ├── migrations/          # Database schema migrations
        ├── static/
        │   ├── css/style.css
        │   ├── images/          # Site logo (logo.PNG), cart icon, social SVGs
        │   └── js/
        │       ├── base.js      # Add-to-cart & live cart counter logic
        │       └── cart.js      # Cart quantity update, removal & WhatsApp helpers
        └── templates/
            ├── base.html
            ├── index.html
            ├── category.html
            ├── search.html
            ├── cart.html
            ├── addtional_pages_template.html
            └── parts/           # Reusable template partials (navbar, hero, products, packages, etc.)
```

---

## 🚀 Getting Started

### Prerequisites

- **Python** 3.8 or higher
- **MySQL** server running locally or remotely
- An **ImgBB API Key** (for automatic image uploads from Django Admin) — get one at [api.imgbb.com](https://api.imgbb.com/)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/codeBOKER/Electron-Store.git
   cd Electron-Store
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate        # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   > **Note**: Since the project uses MySQL (`django.db.backends.mysql`), ensure you also have a MySQL driver installed (e.g., `pip install mysqlclient`).

4. **Configure environment variables**

   Create a `.env` file inside the `src/` directory (next to `manage.py`) or in the repository root:
   ```env
   SECRET_KEY=your-django-secret-key
   DEBUG=True
   ALLOWED_HOSTS=127.0.0.1,localhost

   DB_NAME=electron_store
   DB_USER=your-mysql-user
   DB_PASSWORD=your-mysql-password
   DB_HOST=localhost
   DB_PORT=3306

   IMAGE_API_KEY=your-imgbb-api-key
   ```
   You can generate a Django `SECRET_KEY` with:
   ```bash
   python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   ```

5. **Run database migrations**
   ```bash
   cd src
   python manage.py migrate
   ```

6. **Create an admin superuser**
   ```bash
   python manage.py createsuperuser
   ```

7. **Start the development server**
   ```bash
   python manage.py runserver
   ```
   - **Storefront**: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
   - **Admin Panel**: [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/)

---

## ⚙️ Initial Admin Configuration

After logging into `/admin/`, configure the following records so all pages render properly:

1. **Categories (`الاقسام`)**: Add product categories before creating products.
2. **Additional Page Banners (`صفحات اضافية`)**: Create records corresponding to the banner pages used by the views:
   - `id=1`: New Items (*الجديد*)
   - `id=2`: Popular Items (*الشائعة*)
   - `id=4`: Packages (*حقائب الكترونية*)
3. **WhatsApp Message Template (`رسالة الوتس`)**: Add a `Message` entry defining the header (`head_message`) and footer (`footer_message`) text appended to WhatsApp orders.
4. **Customer Reviews (`مراجعة العملاء`)**: Add customer reviews and enable `CrShow` on at least 3 reviews to populate the homepage testimonial section.

---

## 🔗 Main Routes & Endpoints

| Route | View | Description |
| :--- | :--- | :--- |
| `/` and `/home/` | `IndexView` | Homepage with hero, categories, popular products, packages, about section, and reviews |
| `/search/` | `search_view` | Search across products and packages |
| `/category/<pk>/` | `CategoryDetailView` | Filtered products for a specific category |
| `/packages/` | `packages_veiw` | All electronic kits/packages |
| `/new-items/` | `new_items` | Latest added products and packages |
| `/populer-items/` | `populer_items` | Most clicked products and packages |
| `/cart/` | `cart` | Shopping cart view with WhatsApp checkout |
| `/add-to-cart/product/<id>/` | `add_product_to_cart` | AJAX endpoint to add a product and increment click count |
| `/add-to-cart/package/<id>/` | `add_package_to_cart` | AJAX endpoint to add a package and increment click count |
| `/get-cart-item-count/` | `get_cart_item_count` | Returns JSON count of items in the session cart |
| `/update-cart/<item_id>/` | `update_cart` | Updates cart item quantity via POST JSON |
| `/remove-from-cart/<item_id>/` | `remove_from_cart` | Removes an item from the session cart |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 👤 Author

**codeBOKER**
- GitHub: [@codeBOKER](https://github.com/codeBOKER)
- Instagram: [@aab_bokar](https://instagram.com/aab_bokar)
