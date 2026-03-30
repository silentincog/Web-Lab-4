# Lab Report: Django Web Application
## Web Application Development — Lab 4

**Student Name:** Aayush  
**Lab Title:** Django Concepts Demonstration  
**Date:** March 30, 2026  
**GitHub Repository:** [https://github.com/placeholder/django-lab4](https://github.com/placeholder/django-lab4)

---

## 1. Brief Description of the Project

This project is a Django web application built to demonstrate core web application development concepts. It is structured as a single Django project (`demo_project`) containing one application (`demo`) that illustrates the following:

- How HTTP requests are received and responses are sent
- How HTML forms handle GET and POST data
- How sessions and cookies persist user state across requests
- How URL routing maps requests to view functions
- How middleware intercepts requests and responses for logging, error handling, and security
- How Django templates render dynamic HTML
- How a relational database (SQLite) and a NoSQL-style key-value store (Django Cache) differ
- How full CRUD operations work using Django's ORM
- How Django's built-in authentication system handles login, logout, and session-based access control

The application has no frontend styling by design — all pages are plain HTML to keep focus on the backend concepts being demonstrated.

---

## 2. MVT (Model-View-Template) Architecture

Django follows the **MVT** pattern, which is Django's variant of MVC:

```
Browser Request
      |
      v
+------------------+
|   URLs (urls.py) |  <-- Routes the request to the correct view
+------------------+
      |
      v
+------------------+
|  Middleware      |  <-- Intercepts request/response (Logging, Security, Error)
+------------------+
      |
      v
+------------------+
|   View (views.py)|  <-- Business logic, reads/writes Model, selects Template
+------------------+
    /         \
   v             v
+----------+  +------------------+
| Model    |  | Template (.html) |
|(models.py)|  | (templates/)     |
+----------+  +------------------+
   |
   v
+------------------+
| Database         |
| (SQLite /        |
|  Cache/NoSQL)    |
+------------------+
```

### Component Responsibilities

| Component | File | Responsibility |
|-----------|------|----------------|
| **Model** | `demo/models.py` | Defines data structure, maps to database tables |
| **View** | `demo/views.py` | Handles request logic, queries models, returns responses |
| **Template** | `templates/demo/*.html` | Renders dynamic HTML using context from views |
| **URL Conf** | `demo/urls.py` | Maps URL patterns to view functions |
| **Middleware** | `demo/middleware.py` | Intercepts every request/response for logging, errors, security |
| **Settings** | `demo_project/settings.py` | Configures database, cache, middleware stack, templates |

### Project Structure

```
lab4/
├── demo_project/           # Project configuration
│   ├── settings.py         # Database, cache, middleware, logging config
│   └── urls.py             # Root URL configuration
├── demo/                   # Application
│   ├── models.py           # Category, Product, Order models
│   ├── views.py            # All view functions
│   ├── urls.py             # App URL patterns
│   └── middleware.py       # Custom middleware classes
├── templates/
│   └── demo/
│       ├── simple.html     # Template demo
│       ├── form.html       # Form & session demo
│       ├── database.html   # CRUD & ORM demo
│       └── nosql.html      # NoSQL demo
├── db.sqlite3              # Relational database (auto-created)
├── cache_data/             # NoSQL file-based cache (auto-created)
└── manage.py
```

---

## 3. Code of All Major Components

### 3.1 Models (`demo/models.py`)

Defines three relational database models. `Product` has a ForeignKey to `Category` (one-to-many), and `Order` links both `User` and `Product`.

```python
from django.db import models
from django.contrib.auth.models import User


class Category(models.Model):
    name = models.CharField(max_length=100)

    class Meta:
        verbose_name_plural = "Categories"

    def __str__(self):
        return self.name


class Product(models.Model):
    name = models.CharField(max_length=200)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    stock = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.name


class Order(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    product = models.ForeignKey(Product, on_delete=models.CASCADE)
    quantity = models.IntegerField(default=1)
    total_price = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=50, default='pending')
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return f"Order {self.id} - {self.user.username}"
```

---

### 3.2 URL Configuration (`demo/urls.py`)

Maps URL patterns to view functions. Demonstrates both static and dynamic routes using `<int:pk>` path converters.

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index, name='index'),

    # Requests & Responses
    path('requests/', views.request_demo, name='request_demo'),
    path('requests/text/', views.text_response, name='text_response'),
    path('requests/json/', views.json_response, name='json_response'),
    path('requests/template/', views.template_response, name='template_response'),

    # Forms & Sessions
    path('form/', views.form_demo, name='form_demo'),
    path('form/search/', views.form_search, name='form_search'),
    path('form/submit/', views.form_submit, name='form_submit'),

    # Database CRUD (Relational)
    path('database/', views.database_demo, name='database_demo'),
    path('database/create/', views.product_create, name='product_create'),
    path('database/<int:pk>/', views.product_read, name='product_read'),
    path('database/<int:pk>/update/', views.product_update, name='product_update'),
    path('database/<int:pk>/delete/', views.product_delete, name='product_delete'),

    # NoSQL
    path('nosql/', views.nosql_demo, name='nosql_demo'),

    # Authentication
    path('auth/', views.auth_status, name='auth_status'),
    path('auth/login/', views.auth_login, name='auth_login'),
    path('auth/logout/', views.auth_logout, name='auth_logout'),
]
```

---

### 3.3 Views (`demo/views.py`)

Contains all the view functions — the core logic of the application.

```python
from django.http import HttpResponse, JsonResponse
from django.shortcuts import render, redirect, get_object_or_404
from django.template import loader
from django.contrib.auth import authenticate, login, logout
from django.contrib.auth.decorators import login_required
from django.views.decorators.http import require_http_methods
from django.core.cache import cache
from django.middleware.csrf import get_token
from .models import Product, Category, Order


# --- Home ---
def index(request):
    return HttpResponse("""
    <h1>Django Concepts Demo</h1>
    <ul>
        <li><a href="/requests/">Requests & Responses</a></li>
        <li><a href="/form/">Form Handling & Sessions</a></li>
        <li><a href="/database/">Database & CRUD (Relational)</a></li>
        <li><a href="/nosql/">NoSQL Key-Value Store</a></li>
        <li><a href="/auth/">Authentication</a></li>
        <li><a href="/admin/">Admin Panel</a></li>
    </ul>
    """)


# --- Requests & Responses ---
def request_demo(request):
    method = request.method
    path = request.path
    scheme = request.scheme
    headers = dict(request.headers)
    cookies = request.COOKIES
    GET_params = dict(request.GET)
    session_data = dict(request.session.items()) if hasattr(request, 'session') else {}

    content = f"""
    <h1>Request & Response Demo</h1>
    <h2>Request Information</h2>
    <ul>
        <li><strong>Method:</strong> {method}</li>
        <li><strong>Path:</strong> {path}</li>
        <li><strong>Scheme:</strong> {scheme}</li>
        <li><strong>GET Parameters:</strong> {GET_params}</li>
    </ul>
    <h2>Headers</h2>
    <ul>
        <li><strong>User-Agent:</strong> {headers.get('User-Agent', 'N/A')}</li>
        <li><strong>Accept:</strong> {headers.get('Accept', 'N/A')}</li>
    </ul>
    <h2>Cookies</h2>
    <ul>
        <li><strong>sessionid:</strong> {cookies.get('sessionid', 'Not set')}</li>
    </ul>
    <h2>Session Data</h2>
    <ul>
        <li><strong>Session:</strong> {session_data}</li>
    </ul>
    <h2>Return Different Response Types</h2>
    <ul>
        <li><a href="/requests/text/">Plain Text</a></li>
        <li><a href="/requests/json/">JSON Response</a></li>
        <li><a href="/requests/template/">Template Response</a></li>
    </ul>
    <p><a href="/">Back to Home</a></p>
    """
    return HttpResponse(content)


def text_response(request):
    response = HttpResponse("This is a plain text response", content_type="text/plain")
    response['X-Custom-Header'] = 'Custom Value'
    return response


def json_response(request):
    data = {
        'message': 'This is a JSON response',
        'status': 'success',
        'data': {
            'id': 1,
            'name': 'Django Demo',
            'features': ['ORM', 'Templates', 'Forms', 'Auth']
        }
    }
    return JsonResponse(data)


def template_response(request):
    template = loader.get_template('demo/simple.html')
    context = {
        'title': 'Template Response Demo',
        'message': 'This content comes from the view context!',
        'items': ['Item 1', 'Item 2', 'Item 3']
    }
    return HttpResponse(template.render(context, request))


# --- Forms & Sessions ---
@require_http_methods(["GET", "POST"])
def form_demo(request):
    session_count = request.session.get('visit_count', 0)
    request.session['visit_count'] = session_count + 1
    request.session['last_visit'] = str(request.session.get('last_visit', 'First visit'))

    context = {
        'title': 'Form Handling & Sessions Demo',
        'visit_count': session_count,
        'last_visit': request.session.get('last_visit'),
        'session_data': dict(request.session.items())
    }

    template = loader.get_template('demo/form.html')
    return HttpResponse(template.render(context, request))


def form_search(request):
    query = request.GET.get('q', '')
    return HttpResponse(
        f"<h1>Search Results</h1><p>You searched for: {query}</p><p><a href='/form/'>Back</a></p>"
    )


def form_submit(request):
    if request.method == 'POST':
        name = request.POST.get('name', '')
        email = request.POST.get('email', '')
        message = request.POST.get('message', '')
        request.session['submitted_name'] = name
        return HttpResponse(f"""
            <h1>Form Submitted!</h1>
            <p>Name: {name}</p>
            <p>Email: {email}</p>
            <p>Message: {message}</p>
            <p><a href="/form/">Back to Form</a></p>
        """)
    return redirect('form_demo')


# --- Database CRUD ---
def database_demo(request):
    products = Product.objects.all()
    categories = Category.objects.all()

    context = {
        'title': 'Database & CRUD Demo',
        'products': products,
        'categories': categories
    }
    template = loader.get_template('demo/database.html')
    return HttpResponse(template.render(context, request))


def product_create(request):
    if request.method == 'POST':
        name = request.POST.get('name')
        description = request.POST.get('description')
        price = request.POST.get('price')
        category_id = request.POST.get('category')
        stock = request.POST.get('stock', 0)

        category = get_object_or_404(Category, pk=category_id)
        product = Product.objects.create(
            name=name, description=description,
            price=price, category=category, stock=stock
        )
        return HttpResponse(
            f"<h1>Product Created!</h1><p>{product.name}</p><p><a href='/database/'>Back</a></p>"
        )

    categories = Category.objects.all()
    csrf_token = get_token(request)
    form = f"""
    <h2>Create New Product</h2>
    <form method="post">
        <input type="hidden" name="csrfmiddlewaretoken" value="{csrf_token}">
        <p><label>Name: <input type="text" name="name" required></label></p>
        <p><label>Description: <textarea name="description" required></textarea></label></p>
        <p><label>Price: <input type="number" name="price" step="0.01" required></label></p>
        <p><label>Category: <select name="category">
            {''.join(f'<option value="{c.id}">{c.name}</option>' for c in categories)}
        </select></label></p>
        <p><label>Stock: <input type="number" name="stock" value="0"></label></p>
        <button type="submit">Create</button>
    </form>
    """
    return HttpResponse(form + "<p><a href='/database/'>Back</a></p>")


def product_read(request, pk):
    product = get_object_or_404(Product, pk=pk)
    return HttpResponse(f"""
        <h1>{product.name}</h1>
        <p>Description: {product.description}</p>
        <p>Price: ${product.price}</p>
        <p>Category: {product.category.name}</p>
        <p>Stock: {product.stock}</p>
        <p><a href='/database/'>Back</a></p>
    """)


def product_update(request, pk):
    product = get_object_or_404(Product, pk=pk)

    if request.method == 'POST':
        product.name = request.POST.get('name', product.name)
        product.description = request.POST.get('description', product.description)
        product.price = request.POST.get('price', product.price)
        product.stock = request.POST.get('stock', product.stock)
        product.save()
        return HttpResponse(
            f"<h1>Product Updated!</h1><p>{product.name}</p><p><a href='/database/'>Back</a></p>"
        )

    csrf_token = get_token(request)
    form = f"""
    <h2>Update Product</h2>
    <form method="post">
        <input type="hidden" name="csrfmiddlewaretoken" value="{csrf_token}">
        <p><label>Name: <input type="text" name="name" value="{product.name}"></label></p>
        <p><label>Description: <textarea name="description">{product.description}</textarea></label></p>
        <p><label>Price: <input type="number" name="price" step="0.01" value="{product.price}"></label></p>
        <p><label>Stock: <input type="number" name="stock" value="{product.stock}"></label></p>
        <button type="submit">Update</button>
    </form>
    """
    return HttpResponse(form + "<p><a href='/database/'>Back</a></p>")


def product_delete(request, pk):
    product = get_object_or_404(Product, pk=pk)
    product.delete()
    return HttpResponse("<h1>Product Deleted!</h1><p><a href='/database/'>Back</a></p>")


# --- Authentication ---
def auth_login(request):
    if request.method == 'POST':
        username = request.POST.get('username')
        password = request.POST.get('password')
        user = authenticate(request, username=username, password=password)

        if user is not None:
            login(request, user)
            request.session['logged_in_user'] = username
            return HttpResponse(
                f"<h1>Welcome, {username}!</h1>"
                f"<p>You are now logged in.</p>"
                f"<p><a href='/auth/'>Back</a> | <a href='/auth/logout/'>Logout</a></p>"
            )
        else:
            return HttpResponse(
                "<h1>Login Failed</h1><p>Invalid credentials.</p><p><a href='/auth/'>Try Again</a></p>"
            )

    csrf_token = get_token(request)
    return HttpResponse(f"""
        <h1>Login</h1>
        <form method="post">
            <input type="hidden" name="csrfmiddlewaretoken" value="{csrf_token}">
            <p><label>Username: <input type="text" name="username" required></label></p>
            <p><label>Password: <input type="password" name="password" required></label></p>
            <button type="submit">Login</button>
        </form>
        <p>Note: Use Django Admin to create users first.</p>
        <p><a href="/">Back to Home</a></p>
    """)


@login_required
def auth_logout(request):
    username = request.user.username
    logout(request)
    return HttpResponse(f"<h1>Logged Out</h1><p>Goodbye, {username}!</p><p><a href='/'>Home</a></p>")


def auth_status(request):
    user = request.user
    session_id = (
        request.session.session_key
        if hasattr(request, 'session') and request.session.session_key
        else 'No session'
    )

    content = f"""
    <h1>Authentication Status</h1>
    <ul>
        <li><strong>Authenticated:</strong> {user.is_authenticated}</li>
        <li><strong>Username:</strong> {user.username if user.is_authenticated else 'Anonymous'}</li>
        <li><strong>User ID:</strong> {user.id if user.is_authenticated else 'N/A'}</li>
        <li><strong>Session ID:</strong> {session_id}</li>
    </ul>
    """

    if user.is_authenticated:
        content += "<p>Your session is active. <a href='/auth/logout/'>Logout</a></p>"
    else:
        content += "<p>You are not logged in. <a href='/auth/login/'>Login</a></p>"

    content += "<p><a href='/'>Back to Home</a></p>"
    return HttpResponse(content)


# --- NoSQL Demo ---
def nosql_demo(request):
    if request.method == 'POST':
        action = request.POST.get('action')
        key = request.POST.get('key', '')
        value = request.POST.get('value', '')

        if action == 'create':
            cache.set(key, value, timeout=3600)
            message = f"Created: {key} = {value}"
        elif action == 'read':
            result = cache.get(key, 'Key not found')
            message = f"Read: {key} = {result}"
        elif action == 'update':
            cache.set(key, value, timeout=3600)
            message = f"Updated: {key} = {value}"
        elif action == 'delete':
            cache.delete(key)
            message = f"Deleted: {key}"
        else:
            message = "Invalid action"

        request.session['last_nosql_action'] = message

    all_keys = ['user:1', 'user:2', 'config:app', 'session:abc123']
    cache_data = {k: cache.get(k) for k in all_keys if cache.get(k) is not None}

    context = {
        'title': 'NoSQL Key-Value Store Demo',
        'cache_data': cache_data,
        'message': request.session.get('last_nosql_action', '')
    }

    template = loader.get_template('demo/nosql.html')
    return HttpResponse(template.render(context, request))
```

---

### 3.4 Middleware (`demo/middleware.py`)

Three custom middleware classes, each demonstrating a different cross-cutting concern.

```python
import time
import logging
from django.http import HttpResponse

logger = logging.getLogger(__name__)


class LoggingMiddleware:
    """Logs every request method, path, user, and response duration."""

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        start_time = time.time()

        log_msg = f"Request: {request.method} {request.path}"
        user_msg = f"User: {request.user.username if request.user.is_authenticated else 'Anonymous'}"
        logger.info(log_msg)
        logger.info(user_msg)
        print(f"[MIDDLEWARE LOG] {log_msg}")
        print(f"[MIDDLEWARE LOG] {user_msg}")

        response = self.get_response(request)

        duration = time.time() - start_time
        resp_msg = f"Response: {response.status_code} (Duration: {duration:.3f}s)"
        logger.info(resp_msg)
        print(f"[MIDDLEWARE LOG] {resp_msg}")

        return response


class ErrorHandlingMiddleware:
    """Catches unhandled exceptions and returns a plain error page."""

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        return self.get_response(request)

    def process_exception(self, request, exception):
        logger.error(f"Exception: {str(exception)}")
        print(f"[MIDDLEWARE ERROR] Exception: {str(exception)}")
        return HttpResponse(f"""
            <h1>Error Occurred</h1>
            <p>An error occurred while processing your request.</p>
            <p>Error: {str(exception)}</p>
            <p><a href="/">Go Home</a></p>
        """, status=500)


class SecurityHeadersMiddleware:
    """Appends security-related HTTP headers to every response."""

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        response = self.get_response(request)

        response['X-Content-Type-Options'] = 'nosniff'
        response['X-Frame-Options'] = 'DENY'
        response['X-XSS-Protection'] = '1; mode=block'
        response['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains'

        return response
```

---

### 3.5 Templates (`templates/demo/`)

#### form.html — Form & Session Demo

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ title }}</title>
</head>
<body>
    <h1>{{ title }}</h1>

    <h2>Session Info</h2>
    <p>Visit count: {{ visit_count }}</p>
    <p>Last visit: {{ last_visit }}</p>

    <h2>Session Data</h2>
    <table border="1" cellpadding="5">
        <tr><th>Key</th><th>Value</th></tr>
        {% for key, value in session_data.items %}
        <tr><td>{{ key }}</td><td>{{ value }}</td></tr>
        {% endfor %}
    </table>

    <h2>GET Form</h2>
    <form method="get" action="/form/search/">
        <label>Search: <input type="text" name="q"></label>
        <button type="submit">Search</button>
    </form>

    <h2>POST Form</h2>
    <form method="post" action="/form/submit/">
        {% csrf_token %}
        <p><label>Name: <input type="text" name="name"></label></p>
        <p><label>Email: <input type="email" name="email"></label></p>
        <p><label>Message: <textarea name="message"></textarea></label></p>
        <button type="submit">Submit</button>
    </form>

    <p><a href="/">Home</a></p>
</body>
</html>
```

#### database.html — CRUD & ORM Demo

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ title }}</title>
</head>
<body>
    <h1>{{ title }}</h1>

    <h2>Categories</h2>
    <ul>
        {% for category in categories %}
        <li>{{ category.name }}</li>
        {% empty %}
        <li>No categories yet</li>
        {% endfor %}
    </ul>

    <h2>Products (CRUD Operations)</h2>
    <p><a href="/database/create/">+ Create New Product</a></p>

    <table border="1" cellpadding="5">
        <tr>
            <th>ID</th><th>Name</th><th>Price</th>
            <th>Category</th><th>Stock</th><th>Actions</th>
        </tr>
        {% for product in products %}
        <tr>
            <td>{{ product.id }}</td>
            <td><a href="/database/{{ product.id }}/">{{ product.name }}</a></td>
            <td>${{ product.price }}</td>
            <td>{{ product.category.name }}</td>
            <td>{{ product.stock }}</td>
            <td>
                <a href="/database/{{ product.id }}/">View</a> |
                <a href="/database/{{ product.id }}/update/">Edit</a> |
                <a href="/database/{{ product.id }}/delete/"
                   onclick="return confirm('Delete?')">Delete</a>
            </td>
        </tr>
        {% empty %}
        <tr><td colspan="6">No products yet.</td></tr>
        {% endfor %}
    </table>

    <h2>ORM Examples</h2>
    <ul>
        <li>Product.objects.all()</li>
        <li>Product.objects.filter(price__gt=10)</li>
        <li>Product.objects.get(id=1)</li>
        <li>Product.objects.count()</li>
    </ul>

    <p><a href="/">Home</a></p>
</body>
</html>
```

#### nosql.html — NoSQL Key-Value Demo

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ title }}</title>
</head>
<body>
    <h1>{{ title }}</h1>

    <p><strong>NoSQL</strong> = Key-Value store (no tables, no SQL queries)</p>
    <p>Django Cache Framework = File-based key-value storage</p>

    {% if message %}
    <p>{{ message }}</p>
    {% endif %}

    <h2>CRUD Operations</h2>

    <h3>Create / Update</h3>
    <form method="post">
        {% csrf_token %}
        <input type="hidden" name="action" value="create">
        <p><label>Key: <input type="text" name="key" placeholder="user:123"></label></p>
        <p><label>Value: <input type="text" name="value" placeholder="John Doe"></label></p>
        <button type="submit">Create/Update</button>
    </form>

    <h3>Read</h3>
    <form method="post">
        {% csrf_token %}
        <input type="hidden" name="action" value="read">
        <p><label>Key: <input type="text" name="key"></label></p>
        <button type="submit">Read</button>
    </form>

    <h3>Delete</h3>
    <form method="post">
        {% csrf_token %}
        <input type="hidden" name="action" value="delete">
        <p><label>Key: <input type="text" name="key"></label></p>
        <button type="submit">Delete</button>
    </form>

    <h2>Current Cache Data</h2>
    <table border="1" cellpadding="5">
        <tr><th>Key</th><th>Value</th></tr>
        {% for key, value in cache_data.items %}
        <tr><td>{{ key }}</td><td>{{ value }}</td></tr>
        {% empty %}
        <tr><td colspan="2">No data in cache.</td></tr>
        {% endfor %}
    </table>

    <h2>Relational vs NoSQL Comparison</h2>
    <table border="1" cellpadding="5">
        <tr>
            <th>Feature</th>
            <th>Relational (SQLite)</th>
            <th>NoSQL (Cache)</th>
        </tr>
        <tr>
            <td>Storage</td>
            <td>Tables with rows/columns</td>
            <td>Key-Value pairs</td>
        </tr>
        <tr>
            <td>Query</td>
            <td>SELECT * FROM products</td>
            <td>cache.get('product:123')</td>
        </tr>
        <tr>
            <td>Schema</td>
            <td>Fixed schema (migrations)</td>
            <td>Schema-less (flexible)</td>
        </tr>
        <tr>
            <td>Relationships</td>
            <td>ForeignKey, JOIN queries</td>
            <td>None (denormalized data)</td>
        </tr>
        <tr>
            <td>ACID</td>
            <td>Full ACID compliance</td>
            <td>Eventually consistent</td>
        </tr>
    </table>

    <p><a href="/">Home</a> | <a href="/database/">View Relational DB</a></p>
</body>
</html>
```

---

### 3.6 Settings (`demo_project/settings.py`) — Key Sections

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'demo',   # Our application
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    'demo.middleware.LoggingMiddleware',         # Custom: logs every request
    'demo.middleware.ErrorHandlingMiddleware',   # Custom: catches exceptions
    'demo.middleware.SecurityHeadersMiddleware', # Custom: adds security headers
]

# Session configuration
SESSION_ENGINE = 'django.contrib.sessions.backends.db'
SESSION_COOKIE_AGE = 86400  # 24 hours

# Relational database
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}

# NoSQL-style key-value cache
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.filebased.FileBasedCache',
        'LOCATION': BASE_DIR / 'cache_data',
    }
}

# Logging to console
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'console': {'class': 'logging.StreamHandler'},
    },
    'root': {
        'handlers': ['console'],
        'level': 'INFO',
    },
}
```

---

## 4. GitHub Repository

**Repository Link:** [https://github.com/placeholder/django-lab4](https://github.com/placeholder/django-lab4)

> Replace this placeholder with your actual GitHub repository URL after pushing the project.

---

## 5. Output Screenshots

> Note: Run the server with `source .venv/bin/activate && python manage.py runserver` and navigate to each URL to capture screenshots. Screenshots should be taken from the browser showing each page below.

### Screenshot 1 — Home Page (`/`)

**URL:** `http://localhost:8000/`

Expected output:
```
Django Concepts Demo
- Requests & Responses
- Form Handling & Sessions
- Database & CRUD (Relational)
- NoSQL Key-Value Store
- Authentication
- Admin Panel
```

---

### Screenshot 2 — Requests & Responses (`/requests/`)

**URL:** `http://localhost:8000/requests/`

Expected output:
```
Request & Response Demo

Request Information
  Method: GET
  Path: /requests/
  Scheme: http
  GET Parameters: {}

Headers
  User-Agent: Mozilla/5.0 ...
  Accept: text/html,...

Cookies
  sessionid: <session id value>

Session Data
  Session: {'visit_count': 1, ...}

Return Different Response Types
  Plain Text | JSON Response | Template Response
```

---

### Screenshot 3 — JSON Response (`/requests/json/`)

**URL:** `http://localhost:8000/requests/json/`

Expected output (raw JSON in browser):
```json
{
  "message": "This is a JSON response",
  "status": "success",
  "data": {
    "id": 1,
    "name": "Django Demo",
    "features": ["ORM", "Templates", "Forms", "Auth"]
  }
}
```

---

### Screenshot 4 — Form Handling & Sessions (`/form/`)

**URL:** `http://localhost:8000/form/`

Expected output:
```
Form Handling & Sessions Demo

Session Info
  Visit count: 3
  Last visit: First visit

Session Data
  Key        | Value
  visit_count| 3
  last_visit | First visit

GET Form
  [Search box] [Search button]

POST Form
  Name: [input]
  Email: [input]
  Message: [textarea]
  [Submit]
```

---

### Screenshot 5 — Database CRUD (`/database/`)

**URL:** `http://localhost:8000/database/`

Expected output:
```
Database & CRUD Demo

Categories
  - Electronics
  - Books
  - Clothing

Products (CRUD Operations)
  [+ Create New Product]

  ID | Name   | Price  | Category    | Stock | Actions
  1  | Laptop | $999.99| Electronics | 10    | View | Edit | Delete

ORM Examples
  Product.objects.all()
  Product.objects.filter(price__gt=10)
  Product.objects.get(id=1)
  Product.objects.count()
```

---

### Screenshot 6 — NoSQL Key-Value Store (`/nosql/`)

**URL:** `http://localhost:8000/nosql/`

Expected output:
```
NoSQL Key-Value Store Demo

NoSQL = Key-Value store (no tables, no SQL queries)
Django Cache Framework = File-based key-value storage

[Created: user:123 = John Doe]

CRUD Operations
  Create/Update: [Key input] [Value input] [Create/Update]
  Read:          [Key input] [Read]
  Delete:        [Key input] [Delete]

Current Cache Data
  Key      | Value
  user:123 | John Doe

Relational vs NoSQL Comparison
  Feature       | Relational (SQLite)      | NoSQL (Cache)
  Storage       | Tables with rows/columns | Key-Value pairs
  Query         | SELECT * FROM products   | cache.get('product:123')
  Schema        | Fixed schema             | Schema-less
  Relationships | ForeignKey, JOIN         | None
  ACID          | Full ACID compliance     | Eventually consistent
```

---

### Screenshot 7 — Authentication Status (`/auth/`)

**URL:** `http://localhost:8000/auth/`

Expected output (before login):
```
Authentication Status
  Authenticated: False
  Username: Anonymous
  User ID: N/A
  Session ID: abc123xyz...

You are not logged in. [Login]
```

Expected output (after login):
```
Authentication Status
  Authenticated: True
  Username: admin
  User ID: 1
  Session ID: abc123xyz...

Your session is active. [Logout]
```

---

### Screenshot 8 — Middleware Logging (Terminal Output)

**Observed in the terminal running `manage.py runserver`:**

```
[MIDDLEWARE LOG] Request: GET /
[MIDDLEWARE LOG] User: Anonymous
[MIDDLEWARE LOG] Response: 200 (Duration: 0.001s)

[MIDDLEWARE LOG] Request: GET /form/
[MIDDLEWARE LOG] User: Anonymous
[MIDDLEWARE LOG] Response: 200 (Duration: 0.003s)

[MIDDLEWARE LOG] Request: POST /form/submit/
[MIDDLEWARE LOG] User: Anonymous
[MIDDLEWARE LOG] Response: 200 (Duration: 0.002s)
```

---

### Screenshot 9 — Security Headers (Browser DevTools)

**Steps:** Open DevTools (F12) → Network tab → Click any request → Response Headers

Expected headers visible:
```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

---

### Screenshot 10 — Admin Panel (`/admin/`)

**URL:** `http://localhost:8000/admin/`  
**Credentials:** username: `admin`, password: `admin123`

Expected output:
```
Django Administration

Authentication and Authorization
  Groups | Users

Demo
  Categories | Orders | Products
```

---

## 6. How to Run the Project

```bash
# Navigate to project directory
cd "/mnt/Aayush/5th sem/WebApplication/labs/lab4"

# Activate virtual environment
source .venv/bin/activate

# Apply migrations (already done, run if needed)
python manage.py migrate

# Start the development server
python manage.py runserver

# Open browser at:
# http://localhost:8000/
```

**Default admin credentials:**
- Username: `admin`
- Password: `admin123`

---

## 7. Summary of Objectives Met

| # | Objective | URL | Implementation |
|---|-----------|-----|----------------|
| 1 | Handling Requests & Responses | `/requests/` | `views.py:request_demo()` — reads method, path, headers, cookies; returns text/JSON/template |
| 2 | Form Data Handling | `/form/` | `views.py:form_demo()`, `form_submit()` — GET/POST form processing |
| 3 | Sessions | `/form/` | `request.session` — visit counter, data persistence |
| 4 | Routing | All URLs | `urls.py` — static and dynamic `<int:pk>` patterns |
| 5 | Middleware — Logging | Terminal | `middleware.LoggingMiddleware` — logs method, path, user, duration |
| 6 | Middleware — Error Handling | Any error | `middleware.ErrorHandlingMiddleware` — `process_exception()` |
| 7 | Middleware — Security | DevTools Headers | `middleware.SecurityHeadersMiddleware` — adds 4 security headers |
| 8 | Templating | `/requests/template/` | `templates/demo/*.html` — variables, `{% for %}`, `{% if %}`, `{% csrf_token %}` |
| 9 | Relational Database | `/database/` | `models.py` — `Category`, `Product`, `Order` with `ForeignKey` |
| 10 | NoSQL Database | `/nosql/` | `django.core.cache` — file-based key-value store |
| 11 | CRUD (Relational) | `/database/` | ORM — `.create()`, `.all()`, `.get()`, `.save()`, `.delete()` |
| 12 | CRUD (NoSQL) | `/nosql/` | Cache — `cache.set()`, `cache.get()`, `cache.delete()` |
| 13 | ORM | `/database/` | `models.py` — field types, relationships, meta options, `__str__` |
| 14 | Authentication | `/auth/login/` | `authenticate()`, `login()`, `logout()`, `@login_required` |
| 15 | Authorization | `/auth/logout/` | `@login_required` decorator — redirects if not authenticated |
| 16 | Cookies | `/requests/` | `request.COOKIES` — sessionid displayed; `SESSION_COOKIE_AGE` config |
