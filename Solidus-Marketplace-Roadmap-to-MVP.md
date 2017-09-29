## Overview
Our goal was to narrow down the scope to a few major functional areas and the features needed to get to a viable MVP while giving us flexibility to build upon this moving forward.

## Dev Setup
* Remove references to spree_drop_ship throughout the code, replace with solidus_marketplace
* Update README so contributors can easily clone, install and get up and running hassle-free

## Suppliers
* General Functionality Needed
  * ~~Can have one or more suppliers on the marketplace~~
  * ~~Can have multiple users per supplier~~
  * ~~Supplier users can optionally have admin role~~
  * Supplier users can have other roles
  * Suppliers can sell physical, shipped products (typical online store) or services (e.g. nannies, homework help)
  * Market maker can add products and associate them with a supplier
* Supplier Dashboard
  * For managing relationship with marketplace
  * Supplier can CRUD then own products
  * Favorite products, order management, best sellers, most searched/viewed products, etc
  * Inventory management
  * Shipment management
* Supplier Onboarding
  * Users can independently sign up to be a supplier create/edit
  * Supplier onboarding flow, editable by market maker
* Supplier Order Flow
  * Transactional emails for
    * Orders, shipments, returns, should be editable by supplier
    * Will be supplier notification emails and customer notification emails
      * Will we need emails sent to market maker too?
    * An Order could include products from different Suppliers, so each Supplier to fulfill a given order should get an email, but only with info re: the product(s) they are responsible for fulfilling.

## Payments
* Market maker handles payments for all suppliers in the marketplace
  * Market maker chooses which payment processor(s) to integrate with, based on the options we give them
    * Start with Stripe for now at minimum
    * Anything else we need to integrate with for MVP?
  * Market maker can forward payments to suppliers individually or in bulk
    * How do we want to allow suppliers to receive payments?
  * Market maker can set and retain a certain commission from each order or from each payment made to suppliers
  * Could extract this payment piece into its own gem down the road

## Shipping
* MVP will allow Market Maker to handle shipping for all orders
  * Should be configurable so that later on, we can push shipping management down to the Supplier level and have a configuration setting that allows a marketplace to use one method or the other.
* Drop Ship functionality
