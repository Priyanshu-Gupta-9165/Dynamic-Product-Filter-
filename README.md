# Dynamic Product Filter

A responsive web application that allows users to filter products by category using an animated dropdown menu.

![Dynamic Product Filter](https://img.shields.io/badge/Dynamic-Product_Filter-blue)
![Responsive Design](https://img.shields.io/badge/Design-Responsive-green)
![JavaScript](https://img.shields.io/badge/Code-JavaScript-yellow)

## ✨ Features

- **Dynamic Filtering**: Instantly filter products by category
- **Animated Dropdown**: Smooth, custom-designed dropdown with animations
- **Real Product Images**: High-quality images from Unsplash
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Product Count Display**: Shows the number of filtered products
- **Hover Effects**: Interactive product cards with zoom animations
- **Clean UI**: Modern, visually appealing interface

## 🚀 Live Demo

[View Live Demo](https://priyanshu-gupta-9165.github.io/Dynamic-Product-Filter-/)

## 🛠️ Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Flexbox, Grid, CSS Variables, transitions
- **JavaScript (ES6+)**: DOM manipulation and event handling
- **Font Awesome**: Icons
- **Unsplash**: Product images

## 📁 Project Structure

```
dynamic-product-filter/
│
├── index.html  # Main HTML file
├── style.css   # Stylesheet (if separated)
├── script.js   # JavaScript functionality (if separated)
└── README.md   # Project documentation
```


## 🏁 Getting Started

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Priyanshu-Gupta-9165/dynamic-product-filter.git
# Navigate to the project directory:

```bash
cd dynamic-product-filter
```

Open `index.html` in your browser.

## 💻 Usage

### Basic Usage

- **View All Products:** The application loads showing all available products.
  
- **Filter by Category:**
  - Click the "Filter by Category" dropdown.
  - Select a category from the animated list.
  - The product grid updates instantly.
  
- **Reset Filter:** Select "All Products" to view all items.

- **Interactive Elements:** Hover over products for zoom effects.

### Categories Available

- 📱 Electronics
- 👕 Clothing
- 👟 Footwear
- 🎒 Accessories
- 🏠 Home & Kitchen
- 🏃 Sports & Fitness
- 🎨 Customization

### Adding New Products

Extend the products array in the JavaScript:

```javascript
const newProduct = {
    id: 17,
    name: "Product Name",
    category: "category-name",
    price: 99.99,
    rating: 4.5,
    description: "Product description",
    image: "https://example.com/image.jpg"
};
products.push(newProduct);
```

### Adding New Categories

Add to the dropdown HTML:

```html
<div class="select-item" data-value="new-category">New Category</div>
```

Update products with the new category value.

### Styling Customization

Modify CSS variables for theme changes:

```css
:root {
    --primary-color: #3498db;
    --secondary-color: #2c3e50;
    --accent-color: #e74c3c;
}
```

## 📱 Responsive Design

The application is fully responsive:

- **Desktop:** Multi-column grid layout.
- **Tablet:** Adjusted grid for medium screens.
- **Mobile:** Single column layout.

## 🧪 Browser Compatibility

| Browser  | Version | Status            |
|----------|---------|-------------------|
| Chrome   | 60+     | ✅ Fully supported |
| Firefox  | 55+     | ✅ Fully supported |
| Safari   | 12+     | ✅ Fully supported |
| Edge     | 79+     | ✅ Fully supported |

## 🤝 Contributing

- Fork the project.
- Create your feature branch (`git checkout -b feature/AmazingFeature`).
- Commit your changes (`git commit -m 'Add some AmazingFeature'`).
- Push to the branch (`git push origin feature/AmazingFeature`).
- Open a Pull Request.

## 📝 License

This project is licensed under the MIT License.

## 👨‍💻 Developer

Priyanshu Gupta

- GitHub: @Priyanshu-Gupta-9165

## 🙏 Acknowledgments

- Product images provided by Unsplash.
- Icons by Font Awesome.

## 📞 Support

If you have any questions or issues, please open an issue on GitHub.
# Support
If you have any questions or issues, please open an issue on the GitHub repository.
