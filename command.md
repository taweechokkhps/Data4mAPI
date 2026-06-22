-- 1. ตารางลูกค้า
CREATE TABLE customers (
    customer_id INTEGER PRIMARY KEY,
    name TEXT,
    email TEXT,
    gender TEXT,
    signup_date DATE,
    country TEXT
);

-- 2. ตารางสินค้า
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    product_name TEXT,
    category TEXT,
    price NUMERIC(10, 2),
    stock_quantity INTEGER,
    brand TEXT
);

-- 3. ตารางคำสั่งซื้อ
CREATE TABLE orders (
    order_id INTEGER PRIMARY KEY,
    customer_id INTEGER REFERENCES customers(customer_id),
    order_date DATE,
    total_amount NUMERIC(10, 2),
    payment_method TEXT,
    shipping_country TEXT
);

-- 4. ตารางรายการสินค้าในคำสั่งซื้อ
CREATE TABLE order_items (
    order_item_id INTEGER PRIMARY KEY,
    order_id INTEGER REFERENCES orders(order_id),
    product_id INTEGER REFERENCES products(product_id),
    quantity INTEGER,
    unit_price NUMERIC(10, 2)
);

-- 5. ตารางรีวิวสินค้า
CREATE TABLE product_reviews (
    review_id INTEGER PRIMARY KEY,
    product_id INTEGER REFERENCES products(product_id),
    customer_id INTEGER REFERENCES customers(customer_id),
    rating INTEGER,
    review_text TEXT,
    review_date DATE
);


CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);
CREATE INDEX idx_reviews_product_id ON product_reviews(product_id);

COPY customers FROM '/var/lib/postgresql/data_import/customers.csv' WITH (FORMAT csv, HEADER true, DELIMITER ',');
COPY products FROM '/var/lib/postgresql/data_import/products.csv' WITH (FORMAT csv, HEADER true, DELIMITER ',');
COPY orders FROM '/var/lib/postgresql/data_import/orders.csv' WITH (FORMAT csv, HEADER true, DELIMITER ',');
COPY order_items FROM '/var/lib/postgresql/data_import/order_items.csv' WITH (FORMAT csv, HEADER true, DELIMITER ',');
COPY product_reviews FROM '/var/lib/postgresql/data_import/product_reviews.csv' WITH (FORMAT csv, HEADER true, DELIMITER ',');