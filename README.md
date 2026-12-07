## Arsitektur Database (ERD)

```mermaid
erDiagram
    USERS ||--o{ ORDERS : "membuat"
    CATEGORIES ||--o{ PRODUCTS : "mengelompokkan"
    ORDERS ||--|{ ORDER_ITEMS : "memuat"
    PRODUCTS ||--o{ ORDER_ITEMS : "tercatat_di"
    ORDERS ||--|| PAYMENTS : "dilunasi_via"

    USERS {
        int user_id PK
        varchar nama_lengkap
        varchar email UK
        text alamat_pengiriman
    }

    CATEGORIES {
        int category_id PK
        varchar nama_kategori
    }

    PRODUCTS {
        int product_id PK
        int category_id FK
        varchar nama_produk
        decimal harga
        int stok
    }

    ORDERS {
        int order_id PK
        int user_id FK
        datetime tanggal_order
        varchar status_order
        decimal total_harga
    }

    ORDER_ITEMS {
        int order_item_id PK
        int order_id FK
        int product_id FK
        int kuantitas
        decimal harga_satuan_beli
    }

    PAYMENTS {
        int payment_id PK
        int order_id FK, UK
        varchar metode_pembayaran
        varchar status_bayar
    }
```# ecommerce-erd
