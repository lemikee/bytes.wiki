## Frontend Routes

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `UserDetails`
  * `ReviewsIndex`
    * `ReviewsIndexItem`
* `/businesses`
  * `BusinessIndex`
    * `BusinessIndexItem`
  * `Map`
* `/businesses/:businessId`
  * `BusinessDetails`
  * `ReviewsIndex`
    * `ReviewsIndexItem`
* `/businesses/:businessId/reviews/new`
  * `ReviewForm`
* `/businesses/:businessId/reviews/edit`
  * `ReviewForm`
