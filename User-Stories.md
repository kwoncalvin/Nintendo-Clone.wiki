# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account.

## Products

### Post Product

* A logged in user can post a product
  * When on the `/product/new` form page:
    * I can click a button to submit information and populate a form to create a new product.
    * Other users can see and order my product.
  * When I enter invalid data on the new restaurant form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.

### Viewing user's products

* A logged in user can view their products at the `/products/current` page.
  * While on this page I can view my products and edit or delete them.
  * While on this page, I can click on any of my products and redirect to it's `/products/:id` page.
    * So that I can see the details of my product.

### Updating products

* As a logged in user, I want to be able to edit my products by clicking an Edit button associated with it
  * This will redirect me to the `/products/:id/update` form page.
    * So that I can make permanent changes to my product's detail
  * When I enter invalid data on the edit product form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.

### Deleting Products

* As a logged in user, I want to be able to delete my products by clicking a Delete button associated with the product
  * When I'm on the `/products/current` page:
    * I can click "Delete" to permanently delete a product I have posted.
    * After clicking delete, I want a pop-up window to appear that asks me to confirm my deletion.

### Viewing all products

* As a logged in user or demo-user on the `/products` page, I want to be able to see:
    * The logo that redirects to the home page
    * In the center, will be a search bar
    * On the top right corner, the shopping cart button that displays current order items in a side panel.
  * A category filter bar that shows products in that category
  * Underneath, there is a list of all products organized in tiles so that I can quickly glance at many different options
    * These tiles will have a preview image, product name, star rating, and price.


## Cart

### Viewing cart

* A logged in user can open the cart located at the top right in the nav bar from any page
  * This shows `/cart`:
    * Checkout button with total price
    * List of items with their quantity and price
    * Ability to change quantity of items or remove items completely before checkout.
  * Clicking checkout button leads to * After clicking checkout, redirect to adding:
    * Shipping details
    * Payment details
  * When complete, a page appears notifying user of successful checkout. 

### Updating cart

* A logged in user in the cart can:
  * Adjust quantities of items as desired next to each product listed

### Deleting from cart

* A logged in user in the cart can:
  * Remove products as desired next to each product listed
  * Reset their cart completely using an 'Empty Cart' button.
![image](https://github.com/kwoncalvin/Nintendo-Clone/assets/122849162/86faa210-92fe-439b-93e0-791ef6675381)

