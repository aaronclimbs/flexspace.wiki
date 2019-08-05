## Set up basic routing and make sure it works properly.

## Add template pages (views)

 1. Home Page
 2. Sign Up
 3. Login (could also be on home page)
 4. Create reservation (customer)
 5. Add room (renter)
 6. View rooms added (renter -> api call?)
 6. View all reservations (api call)
 7. View one reservation (customer -> modify/cancel)

## Add user authentication

 1. Can start out as simple plaintext user/password in a database table
 2. Each user has certain access rights and correct options will load in templates based on those rights
 3. As an advanced feature we can look into password hashing/salting to fully secure the app

## Databases

 1. Let's start with SQL but we can talk about Mongo/non-relational
 2. Ultimately the idea is to host on either Amazon, Azure, or Heroku/MariaDB.
 3. We need to figure out tables -> here is a basic list:
  * Users
  * Rooms (tied to users)
  * Reservations (tied to rooms AND users) -> this is where it gets tricky
 4. If we do choose to go the No-SQL route, we'll need to understand how to better model our data.

