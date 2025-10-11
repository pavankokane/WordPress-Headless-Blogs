# WordPress Headless Blogs

A modern, decoupled blogging platform that utilizes WordPress as a headless CMS and a frontend built with Vite, Tailwind CSS, and PostCSS.

## 🚀 Features

- **Headless WordPress Integration**: Utilizes WordPress REST API to fetch content.
- **Modern Frontend Stack**: Built with Vite for fast development and Tailwind CSS for utility-first styling.
- **Optimized Build Process**: Configured with PostCSS for advanced CSS processing.
- **Fast Development & Build**: Powered by Vite for lightning-fast dev server and optimized builds.

---

## 📂 Project Structure

```
WordPress-Headless-Blogs/
├── public/ # Static assets
├── src/
│ ├── components/ # Reusable React/Vue components
│ ├── pages/ # Pages (Home, Blog Post)
│ ├── App.jsx # Main app component
│ └── main.jsx # Entry file
├── .env # Environment variables
├── index.html # Main HTML template
├── package.json # Dependencies and scripts
├── tailwind.config.js # Tailwind CSS configuration
├── postcss.config.js # PostCSS configuration
└── README.md # Project documentation
```


---

## 📦 Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher)  
- [npm](https://www.npmjs.com/)  
- A WordPress instance with REST API enabled

---

## ⚙️ Setup & Installation

1. Clone the repository:

```bash
git clone https://github.com/PavankumarKokane/WordPress-Headless-Blogs.git
cd WordPress-Headless-Blogs
```

2. Install dependencies:
```bash
npm install
```

3. Configure your WordPress API endpoint in .env:
```bash
VITE_WORDPRESS_URL=https://www.domain.com
```

4. Start the development server:
```bash
npm run dev
```

---
## 🎨 Styling with Tailwind CSS

Tailwind CSS is used for utility-first styling. The configuration is in tailwind.config.js and processed with PostCSS.

## 📄 License
This project is licensed under the MIT License.
