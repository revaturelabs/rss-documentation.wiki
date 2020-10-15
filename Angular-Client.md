This client consists of several modules, most importantly: **Cart, Quiz, User, and Inventory**

<img src="https://raw.githubusercontent.com/revaturelabs/rss-documentation/master/diagrams/Project_Architecture.png" width="450" height="400" />

### Common

The common component includes:
- a header component
- a breadcrumb service

### LandingPage

The LandingPage module includes:
- an authentication component
- a landing page component
- a login page component

### Cart

<img src="https://raw.githubusercontent.com/revaturelabs/rss-documentation/master/diagrams/cart_module.png" width="240" height="208" />

- the cart and cart item models
- the service associated with querying the cart backend server
- the select cart component
- the shopping cart component

### Quiz

<img src="https://raw.githubusercontent.com/revaturelabs/rss-documentation/master/diagrams/quiz_module.png" width="400" height="200" />

- an Admin component
  - an edit quiz component
  - an add quiz component
  - a quiz view component
- an Employee component
  - a quiz process component
  - a review quiz component
  - a cheater component
- the service associated with querying the evaluation backend server
- the questions, quiz, quizSubmit, subject, and test-quiz-page-data models

### User

The User module includes:
- an Admin component
  - an admin inventory component
  - an admin page component
  - an admin quiz component
- the service associated with querying the account backend server
- the account and user models

### Inventory

The app-inventory module includes:
- the service associated with querying the inventory backend server
- the product model
- an add item component
- a confirmation modal component
- an inventory item component
- an inventory list component
- an user inventory item component