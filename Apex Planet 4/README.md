# Frontend Development Portfolio

A complete, fully functional website demonstrating practical frontend development skills using only HTML5, CSS3, and Vanilla JavaScript (ES6).

## Project Structure

```
r:\Apex Planet 4\
├── index.html                    # Main landing page with project overview
├── styles.css                    # Shared CSS stylesheet
├── todo-app.html                 # Task 2: To-Do List Application
├── product-listing.html          # Task 3: Product Listing Page
├── portfolio/                    # Task 1: Personal Portfolio Website
│   ├── home.html                 # Portfolio home page
│   ├── about.html                # About page with education and skills
│   ├── projects.html             # Projects page with dynamic project cards
│   └── contact.html              # Contact page with validated form
└── README.md                     # This file
```

## Features

### Task 1 - Personal Portfolio Website
- **Home Page**: Hero section, navigation bar, introduction, and call-to-action
- **About Page**: Education history, skills, and biography
- **Projects Page**: Dynamically displays project cards from JavaScript data
- **Contact Page**: Validated contact form with real-time validation
- Fully responsive design
- Smooth navigation between pages
- Semantic HTML5 markup
- Clean, professional appearance

### Task 2 - To-Do List Application
- Add, edit, and delete tasks
- Mark tasks as completed or pending
- Search tasks by text
- Filter by All, Completed, and Pending
- Clear completed tasks
- Data persistence using Local Storage
- Input validation to prevent empty tasks
- Task statistics display

### Task 3 - Product Listing Page
- 24 sample products with complete data
- Search by product name
- Filter by category (Electronics, Clothing, Home, Sports, Books)
- Filter by price range
- Filter by minimum rating
- Sort by price (ascending/descending)
- Sort alphabetically (A-Z, Z-A)
- Sort by rating (high to low, low to high)
- Dynamic updates without page reload

## Technical Implementation

### Technologies Used
- **HTML5**: Semantic markup, proper document structure
- **CSS3**: Flexbox, CSS Grid, responsive design, CSS variables
- **JavaScript (ES6+)**: Modern syntax, arrow functions, template literals, destructuring, modules

### Key Features
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Accessibility**: Semantic HTML, ARIA labels, keyboard navigation, form labels, alt text
- **Code Quality**: Clean, modular, maintainable code with reusable functions
- **No External Dependencies**: Pure vanilla JavaScript, no frameworks or libraries
- **Local Storage**: Data persistence for the To-Do application

## How to Run

### Option 1: VS Code Live Server (Recommended)
1. Open the project folder in VS Code
2. Install the "Live Server" extension if not already installed
3. Right-click on `index.html` and select "Open with Live Server"
4. The website will open in your default browser

### Option 2: Direct File Opening
1. Navigate to `r:\Apex Planet 4\`
2. Double-click `index.html` to open in your default browser
3. Navigate between pages using the navigation links

### Option 3: Using a Local Server (Python)
If you have Python installed:
```bash
cd "r:\Apex Planet 4"
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

### Option 4: Using a Local Server (Node.js)
If you have Node.js installed:
```bash
cd "r:\Apex Planet 4"
npx http-server
```
Then open the provided URL in your browser.

## File Descriptions

### index.html
Main landing page that provides navigation to all three tasks. Features a hero section and project cards for each component.

### styles.css
Comprehensive stylesheet containing all styling for the entire project. Uses CSS variables for consistent theming and includes responsive breakpoints for mobile devices.

### portfolio/home.html
Portfolio home page with hero section, introduction, and overview of services offered.

### portfolio/about.html
About page displaying education history, skills, and a short biography in a clean, organized layout.

### portfolio/projects.html
Projects page that dynamically renders project cards from a JavaScript array. Each project displays title, description, and technology tags.

### portfolio/contact.html
Contact page with a fully validated form. Features real-time validation, error messages, and success feedback.

### todo-app.html
Complete to-do application with full CRUD operations, search, filtering, and local storage persistence.

### product-listing.html
Product catalog with 24 sample products. Features comprehensive filtering, searching, and sorting capabilities.

## Browser Compatibility

This project is designed to work on all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Opera (latest)

## Code Quality

- **Semantic HTML**: Proper use of HTML5 semantic elements
- **CSS Best Practices**: BEM-like naming, CSS variables, responsive design
- **JavaScript Best Practices**: Modern ES6+ syntax, proper error handling, input validation
- **Accessibility**: ARIA labels, keyboard navigation, screen reader support
- **Performance**: Optimized DOM manipulation, efficient filtering algorithms

## Future Enhancements

Potential improvements for future versions:
- Add dark mode toggle
- Implement more advanced animations
- Add unit tests
- Include more accessibility features
- Add PWA capabilities
- Implement more complex filtering options

## License

This project is created for educational purposes to demonstrate frontend development skills.
