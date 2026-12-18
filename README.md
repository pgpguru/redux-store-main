# Redux Store

This MERN e-commerce application sells example products with a Stripe checkout. It uses Redux to keep the global state of the cart.

> **Context:** I made this project in 2021 as homework for the Columbia Engineering Full Stack Web Development Boot Camp (Unit 22). The boot camp supplied the assignment and some starter code. I do not maintain this project. For my current work, see [pgpguru.github.io](https://pgpguru.github.io/). In the assignment, I changed the state management from the React Context API to Redux.

## Functions

- Shows products and filters them by category.
- Adds products to a cart and keeps the cart in the browser (IndexedDB).
- Sends the cart to a Stripe Checkout test page.
- Shows the order history of the user after the user logs in.

## Technology

| Part | Technology |
| --- | --- |
| Interface | React, Redux, Apollo Client |
| API | GraphQL, Apollo Server, Express |
| Database | MongoDB, Mongoose |
| Payments | Stripe (test mode only) |
| Login | JSON Web Token, bcrypt |

## Install

1. Install [Node.js](https://nodejs.org/) 16. This project uses packages from 2021. Later Node.js versions can show errors.
2. Clone the repository:
   ```bash
   git clone https://github.com/pgpguru/redux-store-main.git
   ```
3. Go to the project folder:
   ```bash
   cd redux-store-main
   ```
4. Install the dependencies:
   ```bash
   npm install
   ```
5. Install [MongoDB Community Server](https://www.mongodb.com/try/download/community) and start it.

## Configure

CAUTION: Use only Stripe **test** keys with this project. Do not put a live Stripe key in the code or in this repository.

| Variable | Value |
| --- | --- |
| `JWT_SECRET` | A long random text that signs login tokens |
| `STRIPE_SECRET_KEY` | Your Stripe **test** secret key, from the Stripe Dashboard (Developers > API keys). Checkout does not work without it. |
| `MONGODB_URI` | The MongoDB connection string (optional on your computer) |

## Start the application

1. Add the example products and the example user:
   ```bash
   npm run seed
   ```
2. Start the server and the client together:
   ```bash
   npm run develop
   ```
3. Open [http://localhost:3000](http://localhost:3000) in a web browser.
4. To pay in checkout, use the Stripe test card `4242 4242 4242 4242`.

