# EduBoard - Student Progress Dashboard

A fully responsive student dashboard UI built with HTML and CSS that simulates a real educational portal displaying academic data, grades, attendance, progress, deadlines, and personal information.

## 🎯 Features

### Layout Structure
- **Sidebar Navigation**: Fixed sidebar with navigation links (Dashboard, Subjects, Attendance, Profile, Settings)
- **Top Header**: Student profile with notifications and user information
- **Main Content Area**: Responsive grid layout with cards and tables

### Design Sections

#### 1. Student Overview Cards
- **GPA Card**: Displays current GPA with change indicator
- **Attendance Card**: Shows attendance percentage with trend
- **Assignments Due Card**: Number of pending assignments
- **Total Credits Card**: Progress towards graduation requirements

#### 2. Progress Table
- **Subject Information**: Course name and code
- **Instructor Details**: Professor information
- **Progress Bars**: Visual progress indicators with percentages
- **Grade Display**: Current grades for each subject
- **Status Badges**: Active/Completed status indicators

#### 3. Upcoming Deadlines Section
- **Date Badges**: Styled date display with day and month
- **Assignment Details**: Title, description, and due time
- **Priority Indicators**: High, Medium, Low priority badges
- **Hover Effects**: Interactive elements with smooth transitions

#### 4. Student Profile Information
- **Profile Avatar**: Student photo with border styling
- **Personal Details**: Name, role, and academic year
- **Academic Information**: Roll number, email, college, department
- **Enrollment Details**: Enrollment date and expected graduation

## 🎨 Design Features

### Styling
- **Modern Color Palette**: Blues, whites, greys with gradient accents
- **Flexbox & Grid Layout**: Responsive design using modern CSS
- **Consistent Spacing**: Proper padding, margins, and shadows
- **Progress Bars**: CSS-only animated progress indicators
- **Badge System**: Color-coded status and priority badges

### Responsive Design
- **Desktop**: Full sidebar with detailed layout
- **Tablet**: Adjusted sidebar width and card layouts
- **Mobile**: Stacked layout with optimized spacing
- **Breakpoints**: 1024px, 768px, and 480px

### Accessibility
- **Semantic HTML**: Proper use of `<nav>`, `<main>`, `<section>`, `<article>`
- **Color Contrast**: High contrast ratios for readability
- **Focus States**: Clear focus indicators for keyboard navigation
- **Reduced Motion**: Respects user's motion preferences
- **Alt Attributes**: Descriptive alt text for images

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required

### Installation
1. Clone or download the project files
2. Open `index.html` in your web browser
3. The dashboard will load with all features and responsive design

### File Structure
```
EduBoard/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and responsive design
└── README.md          # Project documentation
```

## 📱 Responsive Breakpoints

- **Desktop (1024px+)**: Full sidebar, 4-column card grid
- **Tablet (768px-1024px)**: Reduced sidebar, 2-column cards
- **Mobile (480px-768px)**: Stacked layout, single column
- **Small Mobile (<480px)**: Optimized spacing and typography

## 🎯 Key Features Implemented

### ✅ Layout Structure
- [x] Multi-section dashboard with semantic HTML
- [x] Sidebar navigation with icons
- [x] Top navbar with user profile
- [x] Main content area with cards and tables

### ✅ Design Sections
- [x] Sidebar navigation links
- [x] Header with notifications and avatar
- [x] Student overview cards (GPA, Attendance, Assignments, Credits)
- [x] Progress table with completion bars
- [x] Upcoming deadlines with styled badges
- [x] Student profile with detailed information

### ✅ Styling
- [x] Flexbox and Grid layout
- [x] Consistent spacing and shadows
- [x] Progress bars and badges using CSS
- [x] Responsive design for all screen sizes
- [x] Clean color palette with gradients

### ✅ Accessibility & Semantics
- [x] Semantic HTML tags
- [x] Good color contrast
- [x] Readable font sizes
- [x] Alt attributes for images
- [x] Focus states for navigation

## 🎨 Color Scheme

- **Primary**: #667eea to #764ba2 (Gradient)
- **Secondary**: #f5f7fa (Background)
- **Text**: #2c3e50 (Dark), #7f8c8d (Light)
- **Success**: #27ae60 (Green)
- **Warning**: #f39c12 (Orange)
- **Error**: #e74c3c (Red)
- **Info**: #3498db (Blue)

## 🔧 Customization

### Adding New Cards
```html
<div class="card">
    <div class="card-icon">
        <i class="fas fa-icon-name"></i>
    </div>
    <div class="card-content">
        <h3>Card Title</h3>
        <p class="card-value">Value</p>
        <p class="card-change">Description</p>
    </div>
</div>
```

### Adding New Subjects
```html
<tr>
    <td>
        <div class="subject-info">
            <span class="subject-name">Subject Name</span>
            <span class="subject-code">CODE-123</span>
        </div>
    </td>
    <td>Instructor Name</td>
    <td>
        <div class="progress-bar">
            <div class="progress-fill" style="width: 75%"></div>
            <span class="progress-text">75%</span>
        </div>
    </td>
    <td>Grade</td>
    <td><span class="status-badge active">Active</span></td>
</tr>
```

## 📊 Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**Built with ❤️ using HTML and CSS** 