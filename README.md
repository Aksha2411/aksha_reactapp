# Fashion E-Commerce Store

A modern, beautiful React-based fashion e-commerce website with shopping cart and payment demo functionality.

## Features

- 🛍️ **Product Catalog**: Browse through a curated collection of fashion items
- 🛒 **Shopping Cart**: Add items to cart with size and quantity selection
- 💳 **Payment Demo**: Complete checkout flow with payment form (demo only)
- 🎨 **Beautiful UI**: Modern, responsive design with smooth animations
- 📱 **Responsive**: Works perfectly on desktop, tablet, and mobile devices

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

## Project Structure

```
src/
├── components/       # Reusable components (Navbar, ProductCard)
├── context/          # React Context (CartContext)
├── data/            # Static product data
├── pages/           # Page components (Home, Cart, Payment, etc.)
├── App.jsx          # Main app component with routing
└── main.jsx         # Entry point
```

## Technologies Used

- React 18
- React Router DOM
- Vite
- CSS3 (Custom properties, Grid, Flexbox)

## Features in Detail

### Shopping Cart
- Add/remove items
- Update quantities
- Size selection
- Persistent storage (localStorage)
- Real-time total calculation

### Payment Demo
- Form validation
- Card number formatting
- Order summary
- Success confirmation
- Demo only - no actual payment processing

## Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## Preview Production Build

```bash
npm run preview
```

## Deployment

### Deploy to Vercel (Recommended)

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel
```

Or connect your GitHub repository to [Vercel](https://vercel.com) for automatic deployments.

### Deploy to Netlify

1. Install Netlify CLI:
```bash
npm i -g netlify-cli
```

2. Build the project:
```bash
npm run build
```

3. Deploy:
```bash
netlify deploy --prod --dir=dist
```

Or drag and drop the `dist` folder to [Netlify Drop](https://app.netlify.com/drop).

### Deploy to GitHub Pages

1. Install gh-pages:
```bash
npm install --save-dev gh-pages
```

2. Add to package.json scripts:
```json
"deploy": "npm run build && gh-pages -d dist"
```

3. Deploy:
```bash
npm run deploy
```

## Live Demo

Once deployed, you'll get a live URL like:
- Vercel: `https://your-project-name.vercel.app`
- Netlify: `https://your-project-name.netlify.app`
- GitHub Pages: `https://your-username.github.io/your-repo-name`

## License

MIT
