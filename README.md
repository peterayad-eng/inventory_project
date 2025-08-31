# Inventory Management API (Capstone Project)

This is my Backend Capstone project for ALX.  
It is a Django REST Framework-based **Inventory Management API** with complete authentication, real-time inventory tracking, and comprehensive reporting features.

---

## Features
- **JWT Authentication**: Secure token-based authentication.
- **Inventory CRUD**: Full Create, Read, Update, Delete operations.
- **Transactions**: Track inflow (`IN`) and outflow (`OUT`) of stock via transactions.
- **Automatic Stock Updates**: Item quantities are updated automatically using **Django signals** after each transaction.
- **Validation**: Prevents outflow transactions when requested quantity exceeds available stock.
- **Admin Panel**: Manage inventory items and transactions directly through Django Admin.
- **Search & Filtering**: Advanced search across items and transactions
- **User Management**: User isolation and permission controls.
- **Category System**: Organized inventory categorization.
- **Real-time Stock Updates**: Automated quantity adjustments via Django signals.
- **Low Stock Monitoring**: Custom endpoints and filtering for inventory alerts.

---

## Security & Performance
- **User Isolation**: Users can only access their own inventory data
- **Authentication Required**: Protected endpoints with JWT tokens
- **Atomic Transactions**: Database integrity during stock updates

---

## Setup

1. Clone repository and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run migrations:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```
3. Create superuser:
   ```bash
   python manage.py createsuperuser
   ```
4. Start development server:
   ```bash
   python manage.py runserver
   ```

---

## API Endpoints
- **Authentication**:
  - `POST /api/auth/token/` : Obtain JWT tokens.
  - `POST /api/auth/token/refresh/` : Refresh access token
- **Inventory Management**:
  - `GET /api/inventory/items/` : List all inventory items.
  - `POST /api/inventory/items/` : Create new inventory item.
  - `GET /api/inventory/items/?low_stock=true` : Low stock items.
  - `GET /api/inventory/items/?search=<query>` : Search items.
  - `GET /api/inventory/items/?category=<id>` : Filter by category.
  - `GET /api/inventory/items/low_stock/` : Custom low stock endpoint.
- **Transactions**:
  - `GET /api/inventory/transactions/` : All transactions.
  - `POST /api/inventory/transactions/` : Create transaction.
  - `GET /api/inventory/transactions/?item_id=<id>` : Filter by item.
  - `GET /api/inventory/transactions/recent/` : Recent transactions.
- **Categories**:
  - `GET /api/inventory/categories/` : List categories.
  - `POST /api/inventory/categories/` : Create category.

---

## Database Models
- **InventoryItem**:
  - `name` : Item name (required).
  - `description` : Item description.
  - `quantity` : Current stock level (validated ≥ 0).
  - `unit_price` : Price per unit (validated > 0).
  - `category` : ForeignKey to Category.
  - `created_by` : User who created item.
  - `timestamps` : created_at, updated_at.
- **InventoryTransaction**:
  - `item` : Related inventory item.
  - `transaction_type` : IN/OUT (Stock In/Out).
  - `quantity` : Transaction amount (validated > 0).
  - `performed_by` : User who performed transaction.
  - `timestamp` : Automatic transaction time.
- **Category**:
  - `name` : Category name (unique).

---

## Admin Interface
- Access the Django admin at `http://localhost:8000/admin/`:
  - Manage all inventory items and categories.
  - View transaction history with audit trail.
  - Auto-user assignment for new records.
  - Advanced filtering and search capabilities.
  - Bulk actions (restock, export).

---

