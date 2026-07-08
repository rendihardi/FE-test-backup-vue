# Stock Transactions API Contract

This module manages stock adjustments and histories (Stock In, Stock Out, Adjust Stock).

> [!NOTE]
> All transactions are secured against race conditions via pessimistic locking (`lockForUpdate`).

---

## 1. List All Stock Transactions
Retrieve list of transactions.

- **Endpoint:** `GET /api/stock-transactions`
- **Headers:** 
  - `Accept: application/json`
  - `Authorization: Bearer {token}`
- **Authentication:** `auth:sanctum`

### Query Parameters
| Parameter | Type | Required | Rules | Description |
|---|---|---|---|---|
| `search` | string | No | nullable | Search by transaction code, reference document, product name, or category name |
| `limit` | integer | No | nullable, min:1 | Limit the number of records returned |
| `product_id` | string (uuid) | No | nullable | Filter by product ID |
| `type` | string | No | in: IN, OUT, ADJUSTMENT | Filter by transaction type |
| `created_by` | string (uuid) | No | nullable | Filter by user who created |
| `trx_code` | string | No | nullable | Filter by transaction code (supports partial match) |
| `start_date` | date | No | nullable | Filter start date |
| `end_date` | date | No | nullable | Filter end date |
| `sort_by` | string | No | in: trx_code, qty, transaction_date, price, created_at | Field to sort |
| `sort_order` | string | No | in: asc, desc, ASC, DESC | Sorting direction |

### Response
#### Success (200 OK)
```json
{
    "success": true,
    "message": "Data Stock Transaction",
    "data": [
        {
            "id": "019f2fdf-ee31-7128-9f12-def3b5a1cf30",
            "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
            "product": {
                "id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
                "product_name": "Logitech Wireless Mouse"
            },
            "trx_code": "TRX-20260705-0001",
            "type": "IN",
            "qty": 100,
            "stock_before": 0,
            "stock_after": 100,
            "transaction_date": "2026-07-05T01:30:00.000000Z",
            "product_name": "Logitech Wireless Mouse",
            "image": "http://127.0.0.1:8000/storage/products/mouse.jpg",
            "category_name": "Electronics",
            "price": 150000.00,
            "reference_document": "transactions/documents/unique_name.pdf",
            "remarks": "Restock from supplier",
            "creator": {
                "uuid": "019f2fcd-af8d-71d7-89cf-9d21ae545122",
                "name": "Administrator"
            },
            "details": [
                {
                    "id": "019f2fdf-ee32-7128-9f12-def3b5a1cf31",
                    "stock_transaction_id": "019f2fdf-ee31-7128-9f12-def3b5a1cf30",
                    "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
                    "product_code": "P-001",
                    "product_name": "Logitech Wireless Mouse",
                    "category_name": "Electronics",
                    "image": "products/mouse.jpg",
                    "price": 150000.00,
                    "qty": 100,
                    "stock_before": 0,
                    "stock_after": 100,
                    "created_at": "2026-07-05T01:30:00.000000Z",
                    "updated_at": "2026-07-05T01:30:00.000000Z"
                }
            ],
            "created_at": "2026-07-05T01:30:00.000000Z",
            "updated_at": "2026-07-05T01:30:00.000000Z"
        }
    ]
}
```

---

## 2. List Stock Transactions (Paginated)
Retrieve paginated list of stock transactions.

- **Endpoint:** `GET /api/stock-transactions/paginated`
- **Headers:** 
  - `Accept: application/json`
  - `Authorization: Bearer {token}`
- **Authentication:** `auth:sanctum`

### Query Parameters
Include all parameters from **List All Stock Transactions** plus:
| Parameter | Type | Required | Rules | Description |
|---|---|---|---|---|
| `row_per_page` | integer | Yes | required | Number of records per page |

### Response
#### Success (200 OK)
```json
{
    "success": true,
    "message": "Data Stock Transaction",
    "data": {
        "data": [
            {
                "id": "019f2fdf-ee31-7128-9f12-def3b5a1cf30",
                "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
                "product": {
                    "id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
                    "product_name": "Logitech Wireless Mouse"
                },
                "trx_code": "TRX-20260705-0001",
                "type": "IN",
                "qty": 100,
                "stock_before": 0,
                "stock_after": 100,
                "transaction_date": "2026-07-05T01:30:00.000000Z",
                "product_name": "Logitech Wireless Mouse",
                "image": "http://127.0.0.1:8000/storage/products/mouse.jpg",
                "category_name": "Electronics",
                "price": 150000.00,
                "reference_document": "transactions/documents/unique_name.pdf",
                "remarks": "Restock from supplier",
                "creator": {
                    "uuid": "019f2fcd-af8d-71d7-89cf-9d21ae545122",
                    "name": "Administrator"
                },
                "details": [
                    {
                        "id": "019f2fdf-ee32-7128-9f12-def3b5a1cf31",
                        "stock_transaction_id": "019f2fdf-ee31-7128-9f12-def3b5a1cf30",
                        "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
                        "product_code": "P-001",
                        "product_name": "Logitech Wireless Mouse",
                        "category_name": "Electronics",
                        "image": "products/mouse.jpg",
                        "price": 150000.00,
                        "qty": 100,
                        "stock_before": 0,
                        "stock_after": 100,
                        "created_at": "2026-07-05T01:30:00.000000Z",
                        "updated_at": "2026-07-05T01:30:00.000000Z"
                    }
                ],
                "created_at": "2026-07-05T01:30:00.000000Z",
                "updated_at": "2026-07-05T01:30:00.000000Z"
            }
        ],
        "meta": {
            "current_page": 1,
            "from": 1,
            "last_page": 1,
            "path": "http://127.0.0.1:8000/api/stock-transactions/paginated",
            "per_page": 10,
            "to": 1,
            "total": 1
        }
    }
}
```

---

## 3. Create General Stock Transaction
Create a direct transaction (normally done through dedicated endpoints below, but supported for general purposes).

- **Endpoint:** `POST /api/stock-transactions`
- **Headers:** 
  - `Accept: application/json`
  - `Content-Type: application/json`
  - `Authorization: Bearer {token}`
- **Authentication:** `auth:sanctum`

### Request Body
| Field | Type | Required | Rules | Description |
|---|---|---|---|---|
| `type` | string | Yes | in: IN, OUT, ADJUSTMENT | Tipe transaksi |
| `reference_document` | string | No | nullable, max:255 | Jalur file dokumen referensi |
| `remarks` | string | No | nullable | Catatan tambahan |
| `product_id` | string (uuid) | No | required_without:items | ID Produk (format single-product) |
| `qty` | integer | No | required_without:items, min:0 | Kuantitas transaksi (format single-product) |
| `items` | array | No | required_without:product_id, min:1 | Daftar produk (format multi-product) |
| `items.*.product_id` | string (uuid) | Yes (jika items ada) | exists:products,id | ID Produk dalam daftar |
| `items.*.qty` | integer | Yes (jika items ada) | min:0 | Kuantitas produk dalam daftar |

#### Request Body Example 1: Multi-product (Recommended)
```json
{
    "type": "IN",
    "reference_document": "transactions/documents/invoice-123.pdf",
    "remarks": "Restock multiple products",
    "items": [
        {
            "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
            "qty": 50
        },
        {
            "product_id": "019f2fdc-ee40-7195-bf89-ce23a9cf3300",
            "qty": 30
        }
    ]
}
```

#### Request Body Example 2: Single-product (Backward Compatibility)
```json
{
    "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
    "type": "IN",
    "qty": 100,
    "reference_document": "transactions/documents/invoice-123.pdf",
    "remarks": "Restock from supplier"
}
```

---

## 4. Stock In
Add stock to a specific product.

- **Endpoint:** `POST /api/products/{id}/stock-in`
- **Headers:** 
  - `Accept: application/json`
  - `Content-Type: multipart/form-data`
  - `Authorization: Bearer {token}`
- **Authentication:** `auth:sanctum`

### Request Body
| Field | Type | Required | Rules | Description |
|---|---|---|---|---|
| `qty` | integer | Yes | min:1 | Kuantitas penambahan stock |
| `remarks` | string | No | nullable | Catatan tambahan |
| `reference_document` | file | No | nullable, file, mimes:pdf, min:100, max:500 (100KB - 500KB) | File dokumen referensi (PDF) |

#### Request Body Example (Multipart/Form-Data)
- **qty**: `100`
- **remarks**: `Restock from supplier`
- **reference_document**: `[document.pdf (File Upload)]`

#### Response
```json
{
    "success": true,
    "message": "Stock In Success",
    "data": {
        "id": "019f2fdf-ee31-7128-9f12-def3b5a1cf30",
        "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
        "product": null,
        "trx_code": "TRX-20260705-0001",
        "type": "IN",
        "qty": 100,
        "stock_before": 0,
        "stock_after": 100,
        "transaction_date": "2026-07-05T01:30:00.000000Z",
        "product_name": "Logitech Wireless Mouse",
        "image": "http://127.0.0.1:8000/storage/products/mouse.jpg",
        "category_name": "Electronics",
        "price": 150000.00,
        "reference_document": "transactions/documents/unique_name.pdf",
        "remarks": "Restock from supplier",
        "creator": null,
        "details": [
            {
                "id": "019f2fdf-ee32-7128-9f12-def3b5a1cf31",
                "stock_transaction_id": "019f2fdf-ee31-7128-9f12-def3b5a1cf30",
                "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
                "product_code": "P-001",
                "product_name": "Logitech Wireless Mouse",
                "category_name": "Electronics",
                "image": "products/mouse.jpg",
                "price": 150000.00,
                "qty": 100,
                "stock_before": 0,
                "stock_after": 100,
                "created_at": "2026-07-05T01:30:00.000000Z",
                "updated_at": "2026-07-05T01:30:00.000000Z"
            }
        ],
        "created_at": "2026-07-05T01:30:00.000000Z",
        "updated_at": "2026-07-05T01:30:00.000000Z"
    }
}
```

---

## 5. Stock Out
Deduct stock from a specific product.

> [!WARNING]
> If quantity to deduct exceeds the product's `current_stock`, a 500/400 error is returned with message "Insufficient stock".

- **Endpoint:** `POST /api/products/{id}/stock-out`
- **Headers:** 
  - `Accept: application/json`
  - `Content-Type: multipart/form-data`
  - `Authorization: Bearer {token}`
- **Authentication:** `auth:sanctum`

### Request Body
| Field | Type | Required | Rules | Description |
|---|---|---|---|---|
| `qty` | integer | Yes | min:1 | Kuantitas pengurangan stock |
| `remarks` | string | No | nullable | Catatan tambahan |
| `reference_document` | file | No | nullable, file, mimes:pdf, min:100, max:500 (100KB - 500KB) | File dokumen referensi (PDF) |

#### Request Body Example (Multipart/Form-Data)
- **qty**: `10`
- **remarks**: `Dispatch to main store`
- **reference_document**: `[document.pdf (File Upload)]`

#### Response
##### Success (201 Created)
```json
{
    "success": true,
    "message": "Stock Out Success",
    "data": {
        "id": "019f2fe0-ff31-7128-9f12-def3b5a1cf35",
        "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
        "product": null,
        "trx_code": "TRX-20260705-0002",
        "type": "OUT",
        "qty": 10,
        "stock_before": 15,
        "stock_after": 5,
        "transaction_date": "2026-07-05T01:35:00.000000Z",
        "product_name": "Logitech Wireless Mouse",
        "image": "http://127.0.0.1:8000/storage/products/mouse.jpg",
        "category_name": "Electronics",
        "price": 150000.00,
        "reference_document": "transactions/documents/unique_name.pdf",
        "remarks": "Dispatch to main store",
        "creator": null,
        "details": [
            {
                "id": "019f2fe0-ff32-7128-9f12-def3b5a1cf36",
                "stock_transaction_id": "019f2fe0-ff31-7128-9f12-def3b5a1cf35",
                "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
                "product_code": "P-001",
                "product_name": "Logitech Wireless Mouse",
                "category_name": "Electronics",
                "image": "products/mouse.jpg",
                "price": 150000.00,
                "qty": 10,
                "stock_before": 15,
                "stock_after": 5,
                "created_at": "2026-07-05T01:35:00.000000Z",
                "updated_at": "2026-07-05T01:35:00.000000Z"
            }
        ],
        "created_at": "2026-07-05T01:35:00.000000Z",
        "updated_at": "2026-07-05T01:35:00.000000Z"
    }
}
```

##### Failure - Insufficient Stock (500 Internal Server Error)
```json
{
    "success": false,
    "message": "Insufficient stock. Current stock is 5, cannot issue 10.",
    "data": null
}
```

---

## 6. Adjust Stock
Directly override or adjust a product's stock count.

- **Endpoint:** `POST /api/products/{id}/adjust-stock`
- **Headers:** 
  - `Accept: application/json`
  - `Content-Type: multipart/form-data`
  - `Authorization: Bearer {token}`
- **Authentication:** `auth:sanctum`

### Request Body
| Field | Type | Required | Rules | Description |
|---|---|---|---|---|
| `qty` | integer | Yes | min:0 | Nilai stok baru yang disesuaikan |
| `remarks` | string | No | nullable | Catatan tambahan |
| `reference_document` | file | No | nullable, file, mimes:pdf, min:100, max:500 (100KB - 500KB) | File dokumen referensi (PDF) |

#### Request Body Example (Multipart/Form-Data)
- **qty**: `15`
- **remarks**: `Physical audit correction`
- **reference_document**: `[document.pdf (File Upload)]`

#### Response
##### Success (201 Created)
```json
{
    "success": true,
    "message": "Stock Adjustment Success",
    "data": {
        "id": "019f2fe1-aa31-7128-9f12-def3b5a1cf40",
        "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
        "product": null,
        "trx_code": "TRX-20260705-0003",
        "type": "ADJUSTMENT",
        "qty": 15,
        "stock_before": 5,
        "stock_after": 15,
        "transaction_date": "2026-07-05T01:40:00.000000Z",
        "product_name": "Logitech Wireless Mouse",
        "image": "http://127.0.0.1:8000/storage/products/mouse.jpg",
        "category_name": "Electronics",
        "price": 150000.00,
        "reference_document": "transactions/documents/unique_name.pdf",
        "remarks": "Physical audit correction",
        "creator": null,
        "details": [
            {
                "id": "019f2fe1-aa32-7128-9f12-def3b5a1cf41",
                "stock_transaction_id": "019f2fe1-aa31-7128-9f12-def3b5a1cf40",
                "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
                "product_code": "P-001",
                "product_name": "Logitech Wireless Mouse",
                "category_name": "Electronics",
                "image": "products/mouse.jpg",
                "price": 150000.00,
                "qty": 15,
                "stock_before": 5,
                "stock_after": 15,
                "created_at": "2026-07-05T01:40:00.000000Z",
                "updated_at": "2026-07-05T01:40:00.000000Z"
            }
        ],
        "created_at": "2026-07-05T01:40:00.000000Z",
        "updated_at": "2026-07-05T01:40:00.000000Z"
    }
}
```

---

## 7. List Stock Movements History
Retrieve a list of individual product stock movements (Goods IN, Goods OUT, and ADJUSTMENTs).

- **Endpoint:** `GET /api/stock-movements`
- **Headers:** 
  - `Accept: application/json`
  - `Authorization: Bearer {token}`
- **Authentication:** `auth:sanctum`

### Query Parameters
| Parameter | Type | Required | Rules | Description |
|---|---|---|---|---|
| `search` | string | No | nullable | Search by product name, product code, category name, transaction code, or reference document |
| `limit` | integer | No | nullable, min:1 | Limit the number of records returned |
| `product_id` | string (uuid) | No | nullable | Filter by product ID |
| `type` | string | No | in: IN, OUT, ADJUSTMENT | Filter by transaction type |
| `created_by` | string (uuid) | No | nullable | Filter by user who created |
| `trx_code` | string | No | nullable | Filter by transaction code (supports partial match) |
| `start_date` | date | No | nullable | Filter start date |
| `end_date` | date | No | nullable | Filter end date |
| `sort_by` | string | No | in: qty, price, created_at | Field to sort |
| `sort_order` | string | No | in: asc, desc, ASC, DESC | Sorting direction |

### Response
#### Success (200 OK)
```json
{
    "success": true,
    "message": "Data Stock Movement History",
    "data": [
        {
            "id": "019f2fdf-ee32-7128-9f12-def3b5a1cf31",
            "stock_transaction_id": "019f2fdf-ee31-7128-9f12-def3b5a1cf30",
            "trx_code": "TRX-20260705-0001",
            "type": "IN",
            "transaction_date": "2026-07-05T01:30:00.000000Z",
            "reference_document": "transactions/documents/unique_name.pdf",
            "remarks": "Restock from supplier",
            "creator": {
                "uuid": "019f2fcd-af8d-71d7-89cf-9d21ae545122",
                "name": "Administrator"
            },
            "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
            "product": null,
            "product_code": "P-001",
            "product_name": "Logitech Wireless Mouse",
            "category_name": "Electronics",
            "image": "http://127.0.0.1:8000/storage/products/mouse.jpg",
            "price": 150000.00,
            "qty": 100,
            "stock_before": 0,
            "stock_after": 100,
            "created_at": "2026-07-05T01:30:00.000000Z",
            "updated_at": "2026-07-05T01:30:00.000000Z"
        }
    ]
}
```

---

## 8. List Stock Movements History (Paginated)
Retrieve a paginated list of individual product stock movements.

- **Endpoint:** `GET /api/stock-movements/paginated`
- **Headers:** 
  - `Accept: application/json`
  - `Authorization: Bearer {token}`
- **Authentication:** `auth:sanctum`

### Query Parameters
Include all parameters from **List Stock Movements History** plus:
| Parameter | Type | Required | Rules | Description |
|---|---|---|---|---|
| `row_per_page` | integer | Yes | required | Number of records per page |

### Response
#### Success (200 OK)
```json
{
    "success": true,
    "message": "Data Stock Movement History",
    "data": {
        "data": [
            {
                "id": "019f2fdf-ee32-7128-9f12-def3b5a1cf31",
                "stock_transaction_id": "019f2fdf-ee31-7128-9f12-def3b5a1cf30",
                "trx_code": "TRX-20260705-0001",
                "type": "IN",
                "transaction_date": "2026-07-05T01:30:00.000000Z",
                "reference_document": "transactions/documents/unique_name.pdf",
                "remarks": "Restock from supplier",
                "creator": {
                    "uuid": "019f2fcd-af8d-71d7-89cf-9d21ae545122",
                    "name": "Administrator"
                },
                "product_id": "019f2fdc-dd30-7195-bf89-ce23a9cf3200",
                "product": null,
                "product_code": "P-001",
                "product_name": "Logitech Wireless Mouse",
                "category_name": "Electronics",
                "image": "http://127.0.0.1:8000/storage/products/mouse.jpg",
                "price": 150000.00,
                "qty": 100,
                "stock_before": 0,
                "stock_after": 100,
                "created_at": "2026-07-05T01:30:00.000000Z",
                "updated_at": "2026-07-05T01:30:00.000000Z"
            }
        ],
        "meta": {
            "current_page": 1,
            "from": 1,
            "last_page": 1,
            "path": "http://127.0.0.1:8000/api/stock-movements/paginated",
            "per_page": 10,
            "to": 1,
            "total": 1
        }
    }
}
```

---

## 9. Common Failure Scenarios

### Validation Error (422 Unprocessable Content)
Occurs when the payload fails validation rules (e.g. quantity is empty, or the reference document is too small/large or not a PDF).
```json
{
    "success": false,
    "message": "The reference document field must be a file of type: pdf. (and/or) The reference document field must be between 100 and 500 kilobytes.",
    "data": null
}
```

### Product Not Found (404 Not Found)
Occurs when adjusting stock for a non-existent product UUID.
```json
{
    "success": false,
    "message": "Product not found.",
    "data": null
}
```
