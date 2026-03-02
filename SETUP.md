# 🚀 Setup & Development Guide

Complete guide to set up, run, and develop the EduBright platform locally.

## Quick Start (2 minutes)

### Option 1: Direct Browser Opening (Easiest)
```bash
# 1. Clone the repository
git clone https://github.com/yourusername/edubright.git
cd edubright

# 2. Open in browser
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

### Option 2: Local Server (Recommended)

**Python 3:**
```bash
python -m http.server 8000
# Open http://localhost:8000
```

**Node.js (http-server):**
```bash
npm install -g http-server
http-server
# Open http://localhost:8080
```

**Live Server (VS Code Extension):**
1. Install "Live Server" extension
2. Right-click `index.html` → "Open with Live Server"

---

## 📋 Project Structure

```
edubright/
├── index.html           # Complete application (single file)
├── README.md           # Main documentation
├── SETUP.md            # This file
├── LICENSE             # MIT License
├── .gitignore          # Git ignore rules
├── package.json        # (Optional) NPM configuration
└── docs/               # (Optional) Additional documentation
    ├── CONTRIBUTING.md
    ├── ARCHITECTURE.md
    └── API_REFERENCE.md
```

---

## 🔧 Development Environment Setup

### Prerequisites
- Git (for version control)
- A modern code editor (VS Code recommended)
- Web browser
- Node.js/Python (optional, for local server)

### Recommended Setup

#### 1. VS Code Setup
```bash
# Install VS Code
# https://code.visualstudio.com

# Recommended Extensions:
# - Live Server (for local testing)
# - Prettier (for code formatting)
# - HTML/CSS/JavaScript IntelliSense
# - Color Picker
```

#### 2. Clone Repository
```bash
git clone https://github.com/yourusername/edubright.git
cd edubright
```

#### 3. Start Development Server
```bash
# Using Python
python -m http.server 8000

# Using Node
npm install -g http-server
http-server

# Visit: http://localhost:8000
```

---

## 🎨 Customization Guide

### Changing the Color Theme

Edit CSS variables in `index.html` (around line 30):

```css
:root {
    /* Main Colors */
    --primary-orange: #FF8C42;      /* Change primary color */
    --dark-orange: #FF6B1A;         /* Change dark accent */
    --light-orange: #FFA366;        /* Change light accent */
    --accent-orange: #FF9D57;       /* Change accent */
    
    /* Backgrounds */
    --bg-dark: #0F1419;
    --bg-light: #F5F7FA;
    --surface-dark: #1a1f2e;
    --surface-light: #FFFFFF;
    
    /* Text Colors */
    --text-dark: #1a1f2e;
    --text-light: #FFFFFF;
    --text-gray: #6B7280;
}
```

**Example: Change to Blue Theme**
```css
--primary-orange: #3B82F6;      /* Blue */
--dark-orange: #1D4ED8;         /* Dark Blue */
--light-orange: #60A5FA;        /* Light Blue */
--accent-orange: #93C5FD;       /* Accent Blue */
```

### Changing Fonts

```css
/* Display Font (headings) */
@import url('https://fonts.googleapis.com/css2?family=YourFont:wght@700;800&display=swap');

h1, h2, h3, h4, h5, h6 {
    font-family: 'YourFont', sans-serif;
}

/* Body Font (text) */
@import url('https://fonts.googleapis.com/css2?family=YourBodyFont:wght@400;500;600&display=swap');

body {
    font-family: 'YourBodyFont', sans-serif;
}
```

### Adjusting Responsive Breakpoints

Current breakpoint: 768px (tablet)

To change:
```css
/* Change from 768px to 992px */
@media (max-width: 992px) {
    .materials-container {
        grid-template-columns: 1fr;
    }
    /* ... other mobile styles */
}
```

---

## 🧪 Testing

### Manual Testing Checklist

#### Teacher Features
- [ ] Add learning material
- [ ] View material in teacher dashboard
- [ ] Delete material
- [ ] Create exam with 15 questions
- [ ] Verify all questions saved
- [ ] Delete exam
- [ ] Test on mobile/tablet

#### Student Features
- [ ] View learning materials
- [ ] Click "View" on material
- [ ] Take exam
- [ ] Select answers for all questions
- [ ] Change answers
- [ ] Submit exam
- [ ] View results
- [ ] See correct answers highlighted
- [ ] Back to exams and retake

#### Data Persistence
- [ ] Add material
- [ ] Refresh page - material still there
- [ ] Close browser - material persists
- [ ] Open developer tools → Application → localStorage
- [ ] Check `edubright_materials` and `edubright_exams` keys

#### Responsive Design
- [ ] Test on 1920px (desktop)
- [ ] Test on 1024px (tablet landscape)
- [ ] Test on 768px (tablet portrait)
- [ ] Test on 375px (mobile)
- [ ] All layouts should be readable and functional

#### Browser Compatibility
- [ ] Chrome
- [ ] Firefox
- [ ] Safari
- [ ] Edge
- [ ] Mobile Safari (iOS)
- [ ] Chrome Mobile (Android)

### Browser DevTools Debugging

**Check localStorage:**
```javascript
// Open browser console (F12)
console.log(localStorage.getItem('edubright_materials'));
console.log(localStorage.getItem('edubright_exams'));

// Clear data if needed
localStorage.clear();
location.reload();
```

**Test data in console:**
```javascript
// See all stored data
console.log(JSON.parse(localStorage.getItem('edubright_exams')));

// Add test material programmatically
app.addMaterial(
    'Test Material',
    'Test Description',
    'Test Content Here'
);
```

---

## 🔍 Code Structure Overview

### HTML Structure (index.html)

```html
<!-- Header with Navigation -->
<header>
    <logo>EduBright</logo>
    <nav>Home | Teacher | Student</nav>
</header>

<!-- Main Content Container -->
<div class="container">
    <!-- Home Section -->
    <section id="home">...</section>
    
    <!-- Teacher Section -->
    <section id="teacher">...</section>
    
    <!-- Student Section -->
    <section id="student">...</section>
</div>

<!-- Modals for Forms -->
<div id="materialModal">...</div>
<div id="examModal">...</div>

<!-- JavaScript Application -->
<script>
    const app = {
        materials: [],
        exams: [],
        // ... methods
    };
</script>
```

### Key JavaScript Objects

**app.materials**
```javascript
[
    {
        id: 1234567890,
        title: "Chapter 1: Basics",
        description: "Introduction",
        content: "Full content here..."
    }
]
```

**app.exams**
```javascript
[
    {
        id: 1234567890,
        title: "Quiz 1",
        description: "Test your knowledge",
        questions: [
            {
                text: "What is...?",
                options: ["A", "B", "C", "D"],
                correct: 2  // Index of correct answer
            },
            // ... 14 more questions
        ]
    }
]
```

---

## 📦 Adding Features

### Add a New Section

1. **Add HTML:**
```html
<section id="mySection" class="section">
    <h1>My New Section</h1>
    <!-- Content -->
</section>
```

2. **Add navigation button:**
```html
<button class="nav-btn" data-section="mySection">My Section</button>
```

3. **Button is auto-handled by:**
```javascript
document.querySelector(`[data-section="${sectionId}"]`)
// Already setup in setupEventListeners()
```

### Add a New Modal

```html
<!-- 1. Create modal HTML -->
<div id="myModal" class="modal">
    <div class="modal-content">
        <div class="modal-header">
            <h2>My Modal</h2>
            <button class="close-btn" onclick="closeModal('myModal')">&times;</button>
        </div>
        <!-- Content -->
    </div>
</div>

<!-- 2. Open modal -->
<button onclick="openModal('myModal')">Open</button>

<!-- 3. Close button already handled -->
```

### Add Styling for New Elements

```css
.my-element {
    /* Use CSS variables for consistency */
    background: var(--surface-light);
    color: var(--text-dark);
    border: 2px solid var(--border-color);
    border-radius: 10px;
    padding: 20px;
    
    /* Use transitions for animations */
    transition: var(--transition);
}

.my-element:hover {
    box-shadow: var(--shadow);
    transform: translateY(-2px);
}
```

---

## 🚀 Deployment

### Deploy to GitHub Pages

```bash
# 1. Push to GitHub
git add .
git commit -m "Add EduBright platform"
git push origin main

# 2. Go to repository settings
# Settings → Pages → Source → Select 'main' branch

# 3. Site published at:
# https://yourusername.github.io/edubright/
```

### Deploy to Netlify

```bash
# Via Netlify UI:
# 1. Connect GitHub repository
# 2. Build command: (leave empty)
# 3. Publish directory: (leave as /)
# 4. Deploy

# Automatic redeploy on push!
```

### Deploy to Vercel

```bash
# Via Vercel CLI:
vercel

# Or via Vercel dashboard:
# 1. Import from GitHub
# 2. Configure (auto-detected)
# 3. Deploy
```

---

## 📝 Git Workflow

### Committing Changes
```bash
# Check status
git status

# Stage changes
git add .
git add index.html  # Specific file

# Commit with message
git commit -m "Add feature description"

# Push to GitHub
git push origin main
```

### Branching for Features
```bash
# Create feature branch
git checkout -b feature/add-dark-mode

# Make changes...
git add .
git commit -m "Add dark mode"

# Push feature branch
git push origin feature/add-dark-mode

# Create Pull Request on GitHub
# (merge after review)
```

---

## 🐛 Debugging Tips

### Console Logging
```javascript
// Add in your code
console.log('Current exam:', app.exams);
console.log('User answers:', window.currentAnswers);

// Check localStorage
console.log(JSON.parse(localStorage.getItem('edubright_exams')));
```

### Common Issues

**"Data not saving"**
```javascript
// Check if save is being called
app.saveToStorage();

// Verify localStorage exists
console.log(localStorage);

// Clear and retry
localStorage.clear();
```

**"Styles not updating"**
```bash
# Hard refresh browser
Ctrl+Shift+R  # Windows/Linux
Cmd+Shift+R   # macOS

# Or clear browser cache
```

**"Exam not loading"**
```javascript
// Check if exams exist
console.log(app.exams.length);

// Verify exam structure
console.log(app.exams[0]);
```

---

## 📊 Performance Optimization

### Current Performance
- Load time: < 1 second
- File size: ~50KB (minified)
- No external dependencies
- Optimized CSS animations (GPU accelerated)

### Potential Improvements
- Minify HTML/CSS/JavaScript
- Add service worker for offline support
- Optimize images (if added)
- Lazy load modals
- Cache busting for updates

---

## 🤝 Contributing

### Code Style Guide

1. **File Organization**
   - Comments separate sections
   - Related code grouped together
   - Clear function names

2. **CSS Organization**
   ```css
   /* ===== SECTION NAME ===== */
   /* Related styles here */
   ```

3. **JavaScript Organization**
   ```javascript
   // ===== FEATURE NAME =====
   function featureName() {
       // Implementation
   }
   ```

4. **Naming Conventions**
   - Classes: kebab-case (`question-container`)
   - IDs: camelCase (`examInterface`)
   - Variables: camelCase (`currentAnswers`)
   - Functions: camelCase (`submitExam()`)

### Before Submitting PR
- [ ] Code is clean and commented
- [ ] Mobile responsive works
- [ ] No console errors
- [ ] Data persists correctly
- [ ] All features tested

---

## 📚 Resources

### Documentation
- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS Tricks](https://css-tricks.com/)
- [JavaScript.info](https://javascript.info/)

### Tools
- [VS Code](https://code.visualstudio.com/)
- [Chrome DevTools](https://developer.chrome.com/docs/devtools/)
- [Git Guide](https://git-scm.com/doc)

### Design Inspiration
- [Dribbble](https://dribbble.com/)
- [Awwwards](https://www.awwwards.com/)
- [Figma Community](https://www.figma.com/community)

---

## 💡 Support

Need help? Check these resources:
1. **README.md** - Feature documentation
2. **GitHub Issues** - Report bugs
3. **Discussions** - Ask questions
4. **Code Comments** - Inline documentation

---

**Happy developing! 🚀**
