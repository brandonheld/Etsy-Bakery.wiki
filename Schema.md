# Schema 

### Accounts
column name | data type | details
------------|-----------|--------
id | integer (serial) | not null, primary key
userName | string | not null
email | string | not null, indexed, unique
passwordDigest | string | not null
- has many reviews
<br />

### Products
column name | data type | details
------------|-----------|--------
id | integer (serial) | not null, primary key
productName | string | not null
img | url | not null
price | integer | not null
rating | integer | 
description | text | not null
categorie | string | not null
reviewId | integer | foreign key references Reviews(id)   
- has many reviews
<br />

### Reviews (Bonus)
column name | data type | details
------------|-----------|--------
id | integer (serial) | not null, primary key
userName | string  | not null, foreign key references Accounts(name)
productId | integer | not null, foreign key references Products(id)
review | text | not null
- has many userName / Product