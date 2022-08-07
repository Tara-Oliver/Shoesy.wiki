# Database Schema


## `users`
column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on `username` , unique: true
* index on `email`, unique: true
* index on `session_token`, unique true
* has_many reviews
* has_many cart_items

## `product`
column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`name` | string | not null, indexed, unique
`price` | float | not null, indexed, unique
`category` | string | not null
`size` | integer | not null
`description` | text | not null
`seller_id` | integer | not null, foreign key
`quantity` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* has many reviews


## `reviews`
column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`reviewer_id` | integer | not null, indexed, foreign key
`product_id` | integer | not null, indexed, foreign key
`rating` | integer | not null
`body` | text | optional
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `reviewer_id`
* index on `product_id`
* belongs to user
* belongs to product

## `cart`
column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`product_id` | integer | not null, indexed, foreign key
`buyer_id` | integer | not null
`quantity` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* has_many cart_items
* belongs to user

## `cart_items`
column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`product_id` | integer | not null, foreign key
`buyer_id` | integer | not null, foreign key
`quantity` | integer | not null
`size` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* belongs to cart
