
## **HTML**
* `Get / StaticPagesController#root`
  
## **API Endpoints**
### **`users`**
* `POST /api/users` (sign up)
* `GET /api/users/:id` (show the user information, only if the current_user is the user)
### **`session`**
* `POST /api/session` (log in)
* `DELETE /api/session` (logout)
### **`coins`**
* `GET /api/coins` (list all coins)
* `GET /api/coins/:id` (show coin info)
### **`orders`**
* `POST /api/orders` (make a new order, which will update user's cash_balance and user's wallets )
* `GET /api/orders/:user_id` (show a list of the user's past orders)

