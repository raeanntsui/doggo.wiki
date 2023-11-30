# Database Schema (Proposal Ver)
![](https://cdn.discordapp.com/attachments/1110721109076221993/1179461609937190984/image.png?ex=6579de39&is=65676939&hm=8fb29aeedd64f566d12940f6f0d77923e82b6792b28dcd62953bd9ec0cab0a4c&)

```
Table products {
  id integer [primary key]
  shop_owner String
  product_name String
  description String
  category String
  price integer
  created_at timestamp 
}

Table users {
  id integer [primary key]
  first_name String
  last_name String
  password Varchar
  email String
  created_at timestamp
}

Table reviews {
  id integer [primary key]
  user_id integer
  product_id integer
  rating integer
  body text [note: 'Content of the post']
  created_at timestamp
}


Ref: "users"."id" < "products"."shop_owner"
Ref: "users"."id" < "reviews"."user_id"
Ref: "products"."id" < "reviews"."product_id"
```

# Wireframe

## Homepage `/`

![](https://cdn.discordapp.com/attachments/1110721109076221993/1179527707499974737/image.png?ex=657a1bc8&is=6567a6c8&hm=ee2397b937f89ce1f955f1667fced43da3677dac26db30549f68df10f207cbec&)

## All Products `/products`

![](https://cdn.discordapp.com/attachments/1110721109076221993/1179530051562254397/image.png?ex=657a1df6&is=6567a8f6&hm=8333fe117c146ae9a4ea3e8d8783eacaf95006deea3f1298a8803dd888beda53&)

## Product details `/products/:id`

![](https://cdn.discordapp.com/attachments/1110721109076221993/1179532696968499392/image.png?ex=657a206d&is=6567ab6d&hm=0022de92a8f7cdb51ac8a42419e3ae43dd46314337ba1d7182f15d6524695c59&)

# User Stories (Proposal Ver)
# User Stories

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my first name, last name, email address, user status (shop account or customer account), and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form, so that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the landing page.
      - So that I can easily log out to keep my information secure.

## Doggo Products

### Create new product

- As a logged in verified shop account, I want to be able to create a new products on Doggo.
  - When I'm on the `/products/new` page:
    - I would like to be able to enter my product name, description, category, and price on a clearly laid out form, so that my products will show up when someone is looking for it.

### Viewing all Products

- As a logged in _or_ logged out user, I want to be able to view a selection of all the products that matches the filter (product name or category).

  - When I'm on the `/products` page:
    - I can view the 6 most closely matched products, so that I can choose and decide what best fit my search.

- As a logged in _or_ logged out user, I want to be able to view a specific product and its associated product information and reviews.
  - When I'm on the `/products/:id` page:
    - I can view the content of the specific product, as well as the associated information (description, category, price, etc) and reviews, so that I can read and understand what sort of product this shop is running.

### Updating Product

- As a logged in user with the shop owner status, I want to be able to edit my product(s) by clicking an Edit button associated with the product in the user drop down menu.
  - When I'm on the `/products/current` pages:
    - I can click "Edit" to make permanent changes to the products I have listed, so that I can fix any errors I make.

### Deleting Product

- As a logged in user with the shop owner status, I want to be able to delete my product by clicking a Delete button associated with the "Manage Products" anywhere that the product appears.
  - When I'm on the `/products/current` pages:
    - I can click "Delete" to permanently delete a product I have listed.

## Doggo's Product Reviews

### Create new review for a specific product

- As a logged in user, I want to be able to create a new review on a specific product on Doggo.
  - When I'm on the `/products/:id` page:
    - I would like to be able to leave a review for that product regarding my feedback/opinions, so that others may be able to see how this shop conducts their product day to day.

### Viewing all reviews on a specific product

- As a logged in _or_ logged out user, I want to be able to view a selection of all the reviews for a specific product.

  - When I'm on the `/products/:id` page:
    - I can view up to the 8 most recent reviews, so that I can decide if I want to check out this product.

### Updating a review for a specific product

- As a logged in user that has left a review for a specific product, I want to be able to edit my review by clicking an Edit button associated with the product in the review section.
  - When I'm on the `/products/:id` pages:
    - I can click "Edit" to make permanent changes to the review I have posted.
      - So that I can fix/update any errors I make when I wrote the review.

### Deleting a review for a specific product

- As a logged in user that has left a review for a specific product, I want to be able to delete my review by clicking a Delete button associated with the review I left in the review section.
  - When I'm on the `/products/:id` pages:
    - I can click "Delete" button to permanently delete a review I have posted.
      - So when I feel the review is no longer relevant, I can remove it.

# Future Implementation

## Shopping Cart

### Add to cart

- As a logged in user, I can add a specific product to my cart by clicking an "add to cart" button on the product.

### Read cart
- As a logged in user, I can click on the cart button to view the current items I have stored in there for later purchase.

### Update/Delete cart
- As a logged in user, I can delete products from my cart that I no longer wish to purchase.


## Wishlist
### Add to wishlist

- As a logged in user, I can add a specific product to my wishlist for later purchase by clicking the heart icon on a product.

### Read wishlist
- As a logged in user, I can click on the wishlist button from the user dropdown menu to view the current items I have stored in there for later purchase.

### Update/Delete cart
- As a logged in user, I can delete products from my wishlist that I no longer wish to store in there.

