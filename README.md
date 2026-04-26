# Employees Showcase

A modern, interactive web application that showcases employee profiles with a carousel-style interface. Built with HTML, CSS, and Swiper.js for smooth navigation.

## Features

- **Employee Carousel** - Swipe through employee profiles with Swiper.js
- **Employee Cards** - Display employee information including:
  - Profile photo
  - Name and position
  - Star rating
  - Contact number
  - Social media links (Facebook, Instagram, TikTok)
- **Animated Background** - Gradient background with animated circle elements
- **Responsive Design** - Works on desktop and mobile devices
- **Modern UI** - Clean, professional card-based layout with smooth animations

## Project Structure

```
val-emp/
├── index.html          # Main HTML file
├── css/
│   ├── style.css       # Core styling and animations
│   └── cards.css       # Card-specific styles and themes
└── assets/
    ├── favicon.ico     # Website favicon
    └── [employee images]
```

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Styling and animations
- **Swiper.js** - Carousel/slider functionality (v11)
- **Font Awesome** - Icon library (v6.5.1)
- **Google Fonts** - Poppins and JetBrains Mono typography

## Getting Started

1. Clone the repository
2. Open `index.html` in a web browser
3. Click through employee cards using the carousel navigation

## Customization

### Adding Employee Cards

Edit `index.html` to add new employee cards. Each card follows this structure:

```html
<div class="swiper-slide card">
    <div class="card-content">
        <div class="image">
            <img src="assets/[employee-image].jpg" alt="[employee-name]">
        </div>
        <div class="name-position">
            <span class="name">EMPLOYEE NAME</span>
            <span class="position">JOB TITLE</span>
            <div class="rating">
                <i class="fa-solid fa-star"></i>
                <!-- Star ratings -->
            </div>
            <span class="contact-number">CONTACT NUMBER</span>
            <span class="number">000-000-000</span>
        </div>
        <div class="media-icons">
            <!-- Social media buttons -->
        </div>
    </div>
</div>
```

### Styling

- Modify `css/style.css` for global styles and animations
- Customize individual card themes in `css/cards.css`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

Private repository
