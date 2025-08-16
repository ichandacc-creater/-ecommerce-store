# E-Commerce Store

A modern, full-featured e-commerce web application built with React, TypeScript, and Tailwind CSS.

## 🚀 Features

- **User Authentication**: Complete login/register system with profile management
- **Product Catalog**: Browse products with search and filtering capabilities
- **Shopping Cart**: Add/remove items, update quantities
- **Checkout Process**: Secure payment simulation with Stripe integration
- **Order Management**: View order history and download receipts
- **Responsive Design**: Mobile-first design that works on all devices
- **Modern UI**: Built with Shadcn-UI components and Tailwind CSS

## 🛠️ Tech Stack

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS + Shadcn-UI
- **Build Tool**: Vite
- **Routing**: React Router DOM
- **State Management**: React Query + Local Storage
- **Payment**: Stripe (simulated)

## 📦 Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd e-commerce-store
```

2. Install dependencies:
```bash
pnpm install
```

3. Start the development server:
```bash
pnpm run dev
```

4. Build for production:
```bash
pnpm run build
```

## 🌐 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your GitHub repository to Vercel
3. Deploy automatically on every push

### Netlify
1. Build the project: `pnpm run build`
2. Upload the `dist` folder to Netlify
3. Configure custom domain if needed

### GitHub Pages
1. Install gh-pages: `npm install --save-dev gh-pages`
2. Add to package.json scripts: `"deploy": "gh-pages -d dist"`
3. Run: `pnpm run build && pnpm run deploy`

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── ui/             # Shadcn-UI components
│   ├── Layout.tsx      # App layout wrapper
│   ├── ProductCard.tsx # Product display component
│   └── ...
├── pages/              # Page components
│   ├── Index.tsx       # Home/Products page
│   ├── CartPage.tsx    # Shopping cart
│   ├── CheckoutPage.tsx # Checkout process
│   └── ...
├── lib/                # Utility functions
│   ├── auth.ts         # Authentication logic
│   ├── cart.ts         # Cart management
│   ├── stripe.ts       # Payment processing
│   └── ...
└── App.tsx             # Main app component
```

## 🔧 Configuration

The app uses localStorage for data persistence. For production use, consider:
- Database integration (Supabase, Firebase)
- Real payment processing (Stripe, PayPal)
- User session management
- Admin dashboard

## 📄 License

MIT License - feel free to use this project for learning or commercial purposes.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

If you have any questions or need help with deployment, feel free to open an issue!