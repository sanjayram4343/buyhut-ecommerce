# 🛍️ BuyHut E-commerce Store

## Description

Modern e-commerce website built with HTML, CSS, JavaScript and Node.js. BuyHut offers a complete shopping experience with premium products and modern UI.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start BuyHut server
npm run dev

# Visit your store
http://localhost:8888
```

## 🛍️ Featured Products

- **Apple iPhone 13 Pro** (₹89,999) - Premium smartphone with advanced camera
- **Apple MacBook Air M2** (₹114,900) - Powerful laptop for professionals
- **Nike Air Max 270** (₹12,995) - Comfortable running shoes
- **Ray-Ban Aviator Sunglasses** (₹8,999) - Classic style sunglasses
- **Puma T-Shirt (White)** (₹1,299) - Available in sizes S, M, L, XL, XXL
- **Fossil Grant Analog Watch** (₹8,995) - Elegant timepiece
- **Wireless Bluetooth Earbuds** (₹799) - Affordable audio solution

## ✨ Features

- **Modern responsive design** with purple theme
- **Shopping cart** with product images
- **Size selection** for clothing items
- **Image galleries** with thumbnails
- **Fast category filtering**
- **Order success modal**
- **Professional animations** and loading screens
- **Mobile-friendly** responsive design

## Demo

This application is deployed on Vercel Please check it out :smile: [here](https://mern-store-gold.vercel.app).

See admin dashboard [demo](https://mernstore-bucket.s3.us-east-2.amazonaws.com/admin.mp4)

## Docker Guide

To run this project locally you can use docker compose provided in the repository. Here is a guide on how to run this project locally using docker compose.

Clone the repository
```
git clone https://github.com/mohamedsamara/mern-ecommerce.git
```

Edit the dockercompose.yml file and update the the values for MONGO_URI and JWT_SECRET

Then simply start the docker compose:

```
docker-compose build
docker-compose up
```

## Database Seed

* The seed command will create an admin user in the database
* The email and password are passed with the command as arguments
* Like below command, replace brackets with email and password. 
* For more information, see code [here](server/utils/seed.js)

```
npm run seed:db [email-***@****.com] [password-******] // This is just an example.
```

## Install

`npm install` in the project root will install dependencies in both `client` and `server`. [See package.json](package.json)

Some basic Git commands are:

```
git clone https://github.com/mohamedsamara/mern-ecommerce.git
cd project
npm install
```

## ENV

Create `.env` file for both client and server. See examples:

[Frontend ENV](client/.env.example)

[Backend ENV](server/.env.example)


## Vercel Deployment

Both frontend and backend are deployed on Vercel from the same repository. When deploying on Vercel, make sure to specifiy the root directory as `client` and `server` when importing the repository. See [client vercel.json](client/vercel.json) and [server vercel.json](server/vercel.json).

## Start development

```
npm run dev
```

## Languages & tools

- [Node](https://nodejs.org/en/)

- [Express](https://expressjs.com/)

- [Mongoose](https://mongoosejs.com/)

- [React](https://reactjs.org/)

- [Webpack](https://webpack.js.org/)


### Code Formatter

- Add a `.vscode` directory
- Create a file `settings.json` inside `.vscode`
- Install Prettier - Code formatter in VSCode
- Add the following snippet:  

```json

    {
      "editor.formatOnSave": true,
      "prettier.singleQuote": true,
      "prettier.arrowParens": "avoid",
      "prettier.jsxSingleQuote": true,
      "prettier.trailingComma": "none",
      "javascript.preferences.quoteStyle": "single",
    }

```

