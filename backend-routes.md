# Backend Routes

## API Endpoints

### users 

* POST /api/users 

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


