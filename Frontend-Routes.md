**The components are organized as follows:**

* `Root`
  * `App`
    * `NavBar`
    * Main components go here
    * `Footer`

**The following routes will be defined in App:**

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/dashboard`
  * `ProfileComponent`
    * `Portfolio`
    * `Watchlist`
    * `UserWallets`
    * `UserOrders`
* `/markets`
  * `CoinIndex`
    * `CoinIndexItem`
* `/markets/:coinName`
  * `CoinShow`
    * `OrderForm`