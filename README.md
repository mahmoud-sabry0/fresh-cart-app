# 🛒 FreshCart

A full e-commerce front-end built with React. Users can register, log in, browse products by category and brand, manage a cart, enter a shipping address and pay online — all backed by the Route e-commerce API.

**Live demo:** [mahmoud-sabry0.github.io/fresh-cart-app](https://mahmoud-sabry0.github.io/fresh-cart-app/)

![FreshCart home page](1795954591065_image.png)

## Features

- 🔐 **Authentication**: register and log in with form validation (Formik + Yup), token-based sessions and protected routes
- 🛍️ **Products**: home page with sliders, featured products, full product list and a product details page
- 🗂️ **Categories & Brands**: browse products by category or brand
- 🛒 **Cart**: add, remove and update quantities, with a live cart counter
- 🚚 **Checkout**: shipping address form and online payment through a checkout session
- 📦 **Orders**: view all previous orders
- 🔔 Toast notifications, loading spinners and an offline indicator
- 📱 Responsive UI with Bootstrap

## Tech Stack

| Area          | Tech                                                  |
| ------------- | ----------------------------------------------------- |
| UI            | React 18, Bootstrap 5, Bootstrap Icons                |
| Routing       | React Router (`createBrowserRouter`)                  |
| State         | Context API (cart, user), Redux Toolkit               |
| Data fetching | Axios, React Query                                    |
| Forms         | Formik, Yup                                           |
| UX            | react-slick, react-hot-toast, react-spinners, react-helmet, react-detect-offline |
| Backend API   | [Route E-commerce API](https://ecommerce.routemisr.com) |
| Hosting       | GitHub Pages                                          |

## Pages

| Route                      | Page                    |
| -------------------------- | ----------------------- |
| `/`                        | Home                    |
| `/products`                | All products            |
| `/productinfo/:id`         | Product details         |
| `/categories`              | Categories              |
| `/brands`                  | Brands                  |
| `/cart`                    | Cart                    |
| `/shippingaddress/:cartId` | Shipping & payment      |
| `/allorders`               | Order history           |
| `/register`, `/login`      | Authentication          |
| `*`                        | Not found               |

## Project Structure

```
src/
├── Api/              # Axios API helpers
├── Component/
│   ├── Context/      # CartContext, UserContext, CounterContext
│   ├── Layout/       # App shell (Navbar + Outlet + Footer)
│   ├── ProtectedRoute/
│   ├── Home/ Products/ ProductInfo/ FeaturedProducts/
│   ├── Categorirs/ CategorirsSlider/ CategorirsMoving/
│   ├── Brands/ BrandsPi/
│   ├── Cart/ ShippingAddress/ Shipping/ AllOrders/
│   ├── Login/ Register/
│   ├── MainSlider/ Navbar/ Footar/ Notfound/
├── Redux/            # Store and slices
├── imges/            # Static images
├── App.js            # Routes
└── index.js
```

## Getting Started

### Prerequisites

- Node.js 16+ and npm

### Run locally

```bash
git clone https://github.com/mahmoud-sabry0/fresh-cart-app.git
cd fresh-cart-app
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

### Scripts

| Command          | Description                                     |
| ---------------- | ----------------------------------------------- |
| `npm start`      | Run the app in development mode                 |
| `npm run build`  | Production build (also creates `404.html` for SPA routing on GitHub Pages) |
| `npm run deploy` | Build and publish to GitHub Pages               |
| `npm test`       | Run tests                                       |

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Mahmoud Sabry** — [GitHub](https://github.com/mahmoud-sabry0)
