# Responsive Product Card Grid

## Context

This project was built as Task 2 of the FlexiSAF Intermediate Frontend Internship. It demonstrates core CSS concepts and responsive web design principles through a modern product showcase interface.

## Description

This project showcases a responsive product card grid that displays multiple product cards in a clean, modern layout. The project is designed as a CSS refresher to reinforce fundamental frontend development concepts and best practices.

The grid adapts seamlessly across different screen sizes:
- **Mobile devices** (480px and below): 1 column layout
- **Tablets** (481px - 768px): 2 column layout
- **Desktop** (769px and above): 3-4 column responsive grid

The design emphasizes modern UI/UX principles with smooth animations, proper typography hierarchy, and interactive hover effects that enhance user engagement.

## Features

✨ **Responsive Product Card Grid** - Automatically adjusts from 1 to 4 columns based on screen size

🎨 **Modern UI Design** - Clean white cards with soft shadows and rounded corners for a contemporary look

✨ **Hover Animations** - Cards lift up with enhanced shadows, and images zoom smoothly on hover

📝 **Clean Typography** - Professional typography hierarchy with Google Fonts (Poppins) creating clear visual distinction between titles, descriptions, and prices

🛒 **Product Components** - Each card includes product image, title, description, price, and "Add to Cart" button

📱 **Fully Responsive** - Media queries ensure perfect display on mobile, tablet, and desktop devices

## CSS Concepts Demonstrated

### 1. **CSS Properties**
- `margin` and `padding` - Proper spacing inside and between elements
- `border` and `border-radius` - Clean card borders and rounded corners
- `box-shadow` - Multi-level shadows for depth and hover effects
- `background` and `color` - Color theming and contrast
- `transition` - Smooth animations for all interactive elements

### 2. **CSS Selectors**
- **Class selectors** (`.product-card`, `.btn-add-cart`) - Targeting specific elements
- **Descendant selectors** (`.product-card .product-title`) - Styling nested elements
- **Pseudo-classes** (`:hover`, `:active`) - Interactive states
- **Universal selector** (`*`) - Base reset and properties

### 3. **Text and Fonts**
- **Google Fonts** - Poppins font family with weights 300-700
- `font-size` - Varied sizes for hierarchy (0.875rem to 2.5rem)
- `font-weight` - 300-700 weights for emphasis and readability
- `line-height` - Proper line spacing (1.4-1.6) for readability
- `letter-spacing` - Subtle letter spacing (0.2-1px) for premium look

### 4. **Images in CSS**
- `width` and `height` - Set image dimensions
- `object-fit: cover` - Maintain aspect ratio while filling container
- `border-radius` - Rounded image corners
- `transition` and `transform: scale()` - Smooth zoom effect on hover

### 5. **Box Model**
- Proper use of margin between grid items (2rem, 1.5rem, 1rem)
- Padding inside cards (1.5rem, 1.25rem, 1rem)
- Border styling (1px solid, rounded)
- Box-shadow for depth perception

### 6. **Unit Systems: px vs rem vs em**
- **rem units** - Font sizes (1rem = 16px by default) - scales with root font size
- **px units** - Precise measurements (border 1px, shadows 2px/8px)
- **em units** - Button padding (0.75em, 1.25em) - scales with element's font size

### 7. **CSS Grid Layout**
```css
.products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2rem;
}
```
- `auto-fit` - Responsive columns without media queries
- `minmax()` - Minimum and maximum column widths
- `gap` - Consistent spacing between grid items

### 8. **Flexbox**
- Used internally within cards for layout
- Flexbox for product footer (price + button alignment)
- `flex-grow` to push price and button apart
- `flex-direction: column` for vertical card layout

### 9. **Responsive Design & Media Queries**
```css
@media (max-width: 768px) { /* Tablet adjustments */ }
@media (max-width: 480px) { /* Mobile adjustments */ }
```
- Breakpoint at 768px for tablet adaptations
- Breakpoint at 480px for mobile-specific styling
- Responsive font sizes and spacing
- Mobile-first approach with progressive enhancement

## Technologies Used

- **HTML5** - Semantic markup with proper structure
- **CSS3** - Modern CSS with Grid, Flexbox, and animations
- **CSS Grid** - Advanced layout system for responsive card grid
- **Flexbox** - Flexible box layout for component alignment
- **Google Fonts** - Professional typography (Poppins)
- **Media Queries** - Responsive design breakpoints

## File Structure

```
task_2/
├── index.html          # Main HTML file with embedded CSS
├── README.md           # Project documentation
└── confirmation.html   # (Existing file - not modified)
```

## How to Use

1. **Open the file** - Simply open `index.html` in any modern web browser
2. **View responsive design** - Resize your browser window to see the grid adapt
3. **Test interactions** - Hover over cards to see animations and effects
4. **Mobile preview** - Use browser DevTools (F12) → Toggle device toolbar to test mobile layout

## Browser Support

This project uses modern CSS features and works best on:
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Key Learning Outcomes

Through this project, you'll understand:

1. ✅ How to structure HTML for accessibility and semantics
2. ✅ Advanced CSS Grid for responsive layouts
3. ✅ Flexbox for component-level alignment
4. ✅ Typography hierarchy and font sizing strategies
5. ✅ Responsive design with media queries
6. ✅ CSS animations and transitions
7. ✅ Box model and spacing strategies
8. ✅ Unit systems (px, rem, em) and when to use each
9. ✅ Modern CSS best practices
10. ✅ Performance-friendly CSS without JavaScript

## Notes

- No JavaScript is used - all effects are pure CSS
- Images are loaded from placeholder service (placehold.co)
- Design is fully responsive and mobile-first
- All styling is embedded in the HTML file for easy deployment
- The project is production-ready and can be deployed as-is

---

**Built with ❤️ as a CSS Refresher Project**

*Last Updated: March 2026*
