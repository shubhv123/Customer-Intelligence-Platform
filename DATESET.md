# Customers Dataset

- **one row per customer**, with unique `customer_id`, and no missing values. The dataset contains information about the customers, including their unique identifier (`customer_id`), zip code prefix, and city/state information.
- **primary key:** `customer_id`
- **categorical columns are:** `zip_code_prefix`, `city`, `state`
- **ID columns:** `customer_id`
- **location columns:** `customer_zip_code_prefix`, `customer_city`, `customer_state`

---

# Orders Datset

- **one order per row**, with unique `order_id`, and missing values. The dataset contains information about the orders, including their unique identifier (`order_id`), `customer_id`, order status, order purchase timestamp, order approved at timestamp, order delivered carrier date, order delivered customer date, and order estimated delivery date.
- **primary key:** `order_id`
- **categorical columns are:** `order_status`
- **ID columns:** `order_id`, `customer_id` (`order_id <-> customer_id`)
- **missing values** in `order_approved_at`, `order_delivered_carrier_date`, `order_delivered_customer_date`, and `order_estimated_delivery_date` columns. These missing values may indicate that the order has not yet been approved, delivered to the carrier, or delivered to the customer.

---

# Payments Dataset

- **one payment per row**, with unique `payment_id`, and missing values. The dataset contains information about the payments, including their unique identifier (`payment_id`), `order_id`, payment type, payment installments, and payment value.
- **primary key:** `payment_id`
- **categorical columns are:** `payment_type`
- **ID columns:** `payment_id`, `order_id` (`payment_id <-> order_id`)
- **payment installments** and **payment values** columns are numerical and can be used to analyze the payment behavior of customers.
- There are no missing values.

---

# Reviews Dataset

- **one review per row**, with unique `review_id`, and missing values. The dataset contains information about the reviews, including their unique identifier (`review_id`), `order_id`, review score, review comment title, review comment message, and review creation date.
- **primary key:** `review_id` 
- **categorical columns are:** `review_score`, `review_comment_message`
- No use of `reiew_comment_title` column as it is mostly empty and not useful for analysis.
- Missing values in `review_comment_title` and `review_comment_message` columns. These missing values may indicate that the customer did not leave a comment for the review.

---

# Items Dataset

- **one item per row**, with unique `order_id` and `product_id` combination, and no missing values. The dataset contains information about the items in each order, including their unique identifier (`order_id` and `product_id`), `seller_id`, shipping limit date, price, and freight value.
- **primary key:** `order_id` and `product_id` combination
- **categorical columns are:** `seller_id`
- **ID columns:** `order_id`, `product_id`, `seller_id` (`order_id <-> product_id`)
- **price** and **freight_value** columns are numerical and can be used to analyze the pricing and shipping behavior of customers.

---

# Sellers Dataset

- **one seller per row**, with unique `seller_id`, and no missing values. The dataset contains information about the sellers, including their unique identifier (`seller_id`), zip code prefix, and city/state
- **primary key:** `seller_id`
- **categorical columns are:** `seller_zip_code_prefix`, `seller_city`, `seller_state`

---

# Geolocation Dataset

- **one geolocation per row**, with unique `geolocation_id`, and no missing values. The dataset contains information about the geolocations, including their unique identifier (`geolocation_id`), zip code prefix, latitude, longitude, and city/state.
- **primary key:** `geolocation_id`
- **categorical columns are:** `geolocation_zip_code_prefix`, `geolocation_city`, `geolocation_state`
- **numerical columns are:** `geolocation_latitude`, `geolocation_longitude` which can be used to analyze the geolocation characteristics and their impact on customer behavior.

---

# Translation Dataset

- **one translation per row**, with unique `product_category_name`, and no missing values. The dataset contains information about the translations of product category names from Portuguese to English, including their unique identifier (`product_category_name`), product category name in Portuguese, and product category name in English.
- **primary key:** `product_category_name`
- We will use this dataset to translate the product category names in the products dataset from Portuguese to English for better understanding and analysis.