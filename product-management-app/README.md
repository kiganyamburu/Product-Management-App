# Product Management App

A modern Product Management application built with Vue 3, Pinia, and Tailwind CSS that integrates with the DummyJSON API.

## 🚀 Features

- ✅ User Authentication (Login/Logout with token handling)
- ✅ Product Listing with Search and Filter
- ✅ View Product Details
- ✅ Add New Products
- ✅ Delete Products
- ✅ Responsive Design
- ✅ State Management with Pinia
- ✅ Route Protection

## 🛠️ Tech Stack

- **Frontend Framework:** Vue 3 (Composition API)
- **State Management:** Pinia
- **Routing:** Vue Router
- **Styling:** Tailwind CSS
- **HTTP Client:** Axios
- **API:** DummyJSON (https://dummyjson.com)

## 📦 Installation

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Setup Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/product-management-app.git
   cd product-management-app
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. **Open your browser:**
   ```
   http://localhost:5173
   ```

## 🔐 Login Credentials

Use these test credentials to login:

- **Username:** `emilys`
- **Password:** `emilyspass`

Other test users available from DummyJSON:
- Username: `michaelw` / Password: `michaelwpass`
- Username: `sophiab` / Password: `sophiabpass`

## 📁 Project Structure

```
product-management-app/
├── src/
│   ├── assets/         # Static assets and styles
│   ├── components/     # Reusable Vue components
│   ├── router/         # Vue Router configuration
│   │   └── index.js    # Routes and navigation guards
│   ├── stores/         # Pinia stores
│   │   ├── auth.js     # Authentication state management
│   │   └── products.js # Product state management
│   ├── views/          # Page components
│   │   ├── LoginView.vue          # Login page
│   │   ├── ProductListView.vue    # Products listing page
│   │   ├── ProductDetailView.vue  # Product details page
│   │   └── AddProductView.vue     # Add new product page
│   ├── App.vue         # Root component
│   └── main.js         # Application entry point
├── public/             # Public static files
├── index.html          # HTML template
├── package.json        # Project dependencies
├── vite.config.js      # Vite configuration
└── tailwind.config.js  # Tailwind CSS configuration
```

## 🎨 Color Theme

- **Primary Color:** `#000080` (Navy Blue)
- Used for buttons, links, headers, and primary actions

## 🔄 API Integration

The app integrates with DummyJSON API endpoints:

### Authentication
- `POST /auth/login` - User login

### Products
- `GET /products` - Fetch all products
- `GET /products/:id` - Fetch single product
- `GET /products/search?q=query` - Search products
- `POST /products/add` - Add new product
- `PUT /products/:id` - Update product
- `DELETE /products/:id` - Delete product

## 🛡️ Route Protection

The app implements route guards to protect authenticated routes:

- **Public routes:** `/login`
- **Protected routes:** `/products`, `/products/new`, `/products/:id`
- Unauthenticated users are redirected to `/login`
- Authenticated users trying to access `/login` are redirected to `/products`

## 📱 Features Overview

### 1. Login Page
- Clean, centered login form
- Token-based authentication
- Session persistence using localStorage
- Error handling for invalid credentials

### 2. Product List Page
- Table view with product thumbnails
- Real-time search by title/description
- Filter by category
- Stock status indicators
- Add new product button
- Clickable rows for product details

### 3. Product Detail Page
- Full product information display
- Large product images
- Stock availability
- Rating display
- Delete functionality with confirmation
- Back navigation

### 4. Add Product Page
- Comprehensive product form
- Form validation
- Image URL preview
- Category selection
- Success/error notifications

## 🚀 Build & Deployment

### Build for Production

```bash
npm run build
```

### Deploy to GitHub Pages

1. **Update `vite.config.js`:**
   ```javascript
   export default defineConfig({
     plugins: [vue()],
     base: '/product-management-app/',
   })
   ```

2. **Install gh-pages:**
   ```bash
   npm install -D gh-pages
   ```

3. **Add deploy script to `package.json`:**
   ```json
   {
     "scripts": {
       "deploy": "npm run build && gh-pages -d dist"
     }
   }
   ```

4. **Deploy:**
   ```bash
   npm run deploy
   ```

5. **Configure GitHub Pages:**
   - Go to repository Settings → Pages
   - Source: Deploy from branch
   - Branch: `gh-pages`
   - Save

Your app will be live at: `https://YOUR_USERNAME.github.io/product-management-app/`

## 🔧 Development Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Deploy to GitHub Pages
npm run deploy
```

## 🎯 Assumptions & Design Decisions

1. **Token Persistence:** Auth tokens are stored in localStorage for session persistence across page refreshes.

2. **Search Implementation:** Real-time client-side filtering for better UX. Could be replaced with API search for larger datasets.

3. **Route Guards:** Implemented to ensure secure navigation and proper authentication flow.

4. **Error Handling:** User-friendly error messages displayed for all API operations.

5. **Responsive Design:** Mobile-first approach using Tailwind CSS utilities.

6. **State Management:** Pinia stores separate concerns (auth and products) for better maintainability.

## 🐛 Known Limitations

- DummyJSON is a mock API - actual create/update/delete operations don't persist on the server
- Image URLs must be valid and publicly accessible
- No image upload functionality (URL-based only)

## 👨‍💻 Development Notes

- Uses Vue 3 Composition API for cleaner, more maintainable code
- Tailwind CSS utility classes for rapid styling
- Axios for HTTP requests with interceptor support
- Pinia for reactive state management

## 📝 License

This project is developed as a technical assessment for AlienSoft Technologies.

## 📧 Contact

For questions or issues, please contact: hr@aliensoft.co.ke

---

**Developed for AlienSoft Technologies Frontend Technical Test**