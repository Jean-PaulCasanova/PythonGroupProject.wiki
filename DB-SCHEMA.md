Welcome to the PythonGroupProject wiki!

NOTE: The following DB Schema is subject to change upon further development of the project.

__Core tables__

users___________________________________________
Column Name | Data Type | Constraints             
- id        | integer   | (PRIMARY KEY)
- username  | string.   | (UNIQUE)
- email     | email.    | (UNIQUE)
- pswrd_hash| hash.     | character length (>8?)
- first_name| string    | not null
- last_name | string.   | not null
- profile_image_url
- is_artist |           | (BOOLEAN)
- created_at| date      | date
- updated_at| date      | date

products_________________________________________
- id        | integer   | (PRIMARY KEY)
- seller_id | integer   | (FOREIGN KEY -> users.id)
- title     | string    | not null
- descript. |text area  | not null
- price.    | decimal   | not null
- category  | selector  | (album/single/ep)
- genre     | string    | not null
- release_date| date.   | date
- cover_image_url
- audio_preview_url (for bonus feature)
- digital_download_url
- created_at| date      | date
- updated_at| date      | date

reviews___________________________________________
- id        | int       | (PRIMARY KEY)
- user_id   | int       |(FOREIGN KEY -> users.id)
- product_id| (FOREIGN KEY -> products.id)
- rating    | int       | not null
- title.    | string.   | not null
- content.  | text area | not null
- created_at| date      | date
- updated_at| date      | date

shopping_cart_____________________________________
- id        | int       | (PRIMARY KEY)
- user_id   | int.      | (FOREIGN KEY -> users.id)
- product_id| int.      | (FOREIGN KEY -> products.id)
- quantity. | int       | not null
- created_at| date      | date

wish_list_________________________________________
- id.       | int.      | (PRIMARY KEY)
- user_id   | int       | (FOREIGN KEY -> users.id)
- product_id| int.      | (FOREIGN KEY -> products.id)
- created_at| date      | date

orders/transactions_______________________________
- id.       | int.      | (PRIMARY KEY)
- user_id.  | int.      | (FOREIGN KEY -> users.id)
- total_amnt| decimal   | not null
- status    | ???       |(pending/completed/cancelled)
- created_at| date      | date
- updated_at| date      | date

order_items________________________________________
- id        | int.      | (PRIMARY KEY)
- order_id  | int.      | (FOREIGN KEY -> orders.id)
- product_id| int.      | (FOREIGN KEY -> products.id)
- quantity  | int.      | not null
- price.    | decimal.  | (FOREIGN KEY -> products.price)