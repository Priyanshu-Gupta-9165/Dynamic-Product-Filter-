# Dynamic Product Filter - README 📋 

## Project Overview
A responsive web application that allows users to filter products by category using an animated dropdown menu. The interface features real product images, smooth animations, and an intuitive user experience.

![Dynamic Product Filter](https://img.shields.io/badge/Dynamic-Product_Filter-blue)
![Design](https://img.shields.io/badge/Design-Responsive-green)
![Code](https://img.shields.io/badge/Code-JavaScript-yellow)

## ✨ Features
- **Dynamic Filtering**: Instantly filter products by category
- **Animated Dropdown**: Smooth, custom-designed dropdown with animations
- **Real Product Images**: High-quality images from Unsplash
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Product Count Display**: Shows the number of filtered products
- **Hover Effects**: Interactive product cards with zoom animations
- **Clean UI**: Modern, visually appealing interface

## 🛠️ Technologies Used
### HTML5
- Semantic markup structure

### CSS3
- Flexbox and Grid layouts
- CSS Variables for consistent theming
- Smooth transitions and animations
- Responsive design principles

### JavaScript (ES6+)
- DOM manipulation
- Event handling
- Dynamic content rendering

### Other Libraries
- **Font Awesome**: Icons for enhanced UI
- **Unsplash**: High-quality product images

## 📁 File Structure
```
dynamic-product-filter/
│
├── index.html  # Main HTML file
├── style.css   # Stylesheet (if separated)
├── script.js   # JavaScript functionality (if separated)
└── README.md   # Project documentation
```

## 🚀 Getting Started
### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required

### Installation
1. Clone or download the repository
2. Open `index.html` in your web browser
3. The application will load immediately

### Usage
- **View All Products**: The page loads showing all available products
- **Filter by Category**:
  - Click the dropdown menu labeled "Filter by Category"
  - Select a category from the animated list
  - The product grid will update instantly
- **Reset Filter**: Select "All Products" to view all items again
- **Product Interaction**: Hover over product cards to see zoom effects

## 🎨 Customization
### Adding New Products
To add new products, extend the products array in the JavaScript section:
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
Add a new option to the dropdown HTML:
```html
::: {.select-item data-value="new-category"}
New Category
:::
```
Ensure products have the matching category value.

### Styling Customization
Modify CSS variables at the top of the style section to change the color scheme:
```css
:root { 
  --primary-color: #3498db; /* Main blue color */
  --secondary-color: #2c3e50; /* Dark text color */ 
  --accent-color: #e74c3c; /* Accent color */ 
  /* Add more variables as needed */ 
}
```

## 📱 Responsive Design
The application is fully responsive and adapts to different screen sizes:
- **Desktop**: Full grid layout with multiple columns
- **Tablet**: Adjusted grid for medium screens
- **Mobile**: Single column layout for optimal mobile viewing

## 🔧 Browser Compatibility
- Chrome (recommended)
- Firefox
- Safari
- Edge
- iOS Safari
- Android Chrome

# Contributing
Contributions are welcome! Please feel free to submit a Pull Request.
1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

# License
This project is open source and available under the MIT License.

# Developer
Priyanshu Gupta  
GitHub: [@Priyanshu-Gupta-9165](https://github.com/Priyanshu-Gupta-9165)

# Acknowledgments
- Product images provided by Unsplash
- Icons by Font Awesome
- Inspiration from modern e-commerce interfaces

# Support
If you have any questions or issues, please open an issue on the GitHub repository.
