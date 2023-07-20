# Backend Routes

## HTML

* `GET /`


## API Endpoints

### users 

* `POST /api/users` - signup page  

### session 

* `GET /api/session` - this restores a users session
* `POST /api/session` - this logs in the current user 
* `DELETE /api/session` - this logs out the current user 

### cart 

* `GET /api/cart` - this retrieves the cart 
* `POST /api/cart` - this adds a product to the cart 
* `PATCH /api/cart` - this will update the cart if any changes are made 
* `DELETE /api/cart` - this will remove an item from the cart 

### products 

* `GET /api/products` - this will show all the products 
* `GET /api/products/:id` - this will show the specific item chosen 

### reviews

* `GET /api/products/:id/reviews` - this allows users to get all the reviews for a specific product
* `POST /api/products/:id/reviews` - this allows a users to leave a review on a specific product
* `PATCH /api/reviews/:id` - this allows the user to edit their review 
* `DELETE /api/reviews/:id` - this will allow the user to delete a review using the specified id 


