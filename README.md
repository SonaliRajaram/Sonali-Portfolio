# SONALI RAJARAM - Portfolio

<div align="center">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen" alt="Status">
  <img src="https://img.shields.io/badge/Version-2.0-blue" alt="Version">
  <img src="https://img.shields.io/badge/ML--Engineer-Expert-orange" alt="ML Engineer">
  <img src="https://img.shields.io/badge/NLP--Researcher-Specialist-purple" alt="NLP Researcher">
</div>

## Live Demo
[View Portfolio](https://sonali-rajaram.github.io/portfolio) *(Replace with your actual deployment URL)*

## About
A cutting-edge, interactive portfolio website showcasing my expertise as an ML Engineer and NLP Researcher. Built with modern web technologies featuring a hacker-themed terminal interface, voxel world game, and responsive design.

**CGPA: 9.40** | **VIT Vellore** | **M.Tech Integrated Data Science**

## Features

### Core Sections
- **Hero Section**: Professional introduction with profile image
- **Skills Inventory**: Technical skills with pixel-art styling
- **Projects Showcase**: Featured ML/NLP projects with GitHub links
- **Education Timeline**: Academic achievements and certifications
- **Interactive Terminal**: Hacker-themed command interface
- **Game**: Voxel game built with Canvas API
- **Contact Portal**: Direct links to professional profiles

### Interactive Terminal Commands
```bash
help          # Display available commands
about         # Personal introduction
projects      # View project details
skills        # Technical expertise overview
education     # Academic background
ascii         # ASCII art display
github        # Open GitHub profile
linkedin      # Open LinkedIn profile
clear         # Clear terminal
matrix        # Secret Matrix mode
```


## Technologies Used

### Frontend Stack
- **HTML5**: Semantic markup and structure
- **CSS3**: Custom pixel-art styling, animations, responsive design
- **Vanilla JavaScript**: Interactive features, game logic, terminal interface

### Key Libraries & APIs
- **Canvas API**: Game rendering and pixel art
- **Intersection Observer**: Scroll-based animations
- **RequestAnimationFrame**: Smooth game loop
- **Local Storage**: Game state persistence (future feature)

### Design Philosophy
- **Pixel Art Aesthetics**: Retro gaming-inspired design
- **Hacker Theme**: Terminal interface and cyberpunk elements
- **Responsive Design**: Mobile-first approach
- **Performance Optimized**: Lightweight, fast-loading

## Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No server required - runs entirely in browser

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/SonaliRajaram/portfolio.git
   cd portfolio
   ```

2. **Open in browser**
   ```bash
   # Simply open index.html in your web browser
   # Or use a local server for better experience
   python -m http.server 8000
   # Then visit http://localhost:8000
   ```

3. **Deploy to GitHub Pages**
   ```bash
   git add .
   git commit -m "Update portfolio"
   git push origin main
   ```

## Project Structure
```
portfolio/
├── index.html          # Main portfolio file
├── Sonali_CSE.jpg      # Profile image
├── README.md          # This file
└── .git/              # Git repository
```

## Customization Guide

### Changing Profile Image
1. Replace `Sonali_CSE.jpg` with your image
2. Update the `src` attribute in the hero section:
   ```html
   <img id="avatar-img" src="your-image.jpg" alt="Profile Image" />
   ```

### Modifying Terminal Commands
Edit the `DATA` object in `index.html`:
```javascript
const DATA = {
  about: `Your custom content here`,
  // Add more commands...
};
```

### Updating Contact Information
Modify the contact section in `index.html`:
```html
<a href="mailto:your-email@example.com">your-email@example.com</a>
<a href="https://github.com/yourusername">github.com/yourusername</a>
```

## Key Achievements

### Academic Excellence
- **CGPA**: 9.40/10.0
- **Institution**: VIT Vellore
- **Program**: M.Tech Integrated Data Science

### Professional Skills
- **Machine Learning**: TensorFlow, PyTorch, Scikit-learn
- **NLP**: BERT, GPT, Transformer models
- **Programming**: Python, Java, JavaScript, SQL
- **Tools**: Docker, Git, AWS, FastAPI

### Featured Projects
- **UniGenAI**: Unified Generative AI framework
- **NLP Research**: Advanced language models
- **ML Pipelines**: Production-ready ML systems

## Development

### Local Development
```bash
# Start local server
python -m http.server 8000

# Or using Node.js
npx serve .

# Or using PHP
php -S localhost:8000
```

### Browser Compatibility
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

## Responsive Design
- **Desktop**: Full feature set with side-by-side layout
- **Tablet**: Optimized spacing and touch controls
- **Mobile**: Stacked layout with touch-friendly interface

## Color Scheme
```css
--night: #0a0a0a;      /* Background */
--emerald: #00d4aa;    /* Primary accent */
--gold: #ffd700;       /* Secondary accent */
--text-main: #ffffff;  /* Primary text */
--text-dim: #888888;   /* Secondary text */
```

## Contributing
This is a personal portfolio project. For suggestions or improvements:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## License
This project is open source and available under the [MIT License](LICENSE).

## Contact
- **Email**: sonalirajaram1@gmail.com
- **LinkedIn**: [Sonali Rajaram](https://linkedin.com/in/sonali-rajaram)
- **GitHub**: [SonaliRajaram](https://github.com/SonaliRajaram)
- **Portfolio**: [sonali-rajaram.github.io](https://sonali-rajaram.github.io)

---

<div align="center">
  <p><strong>Built with ❤️ and lots of ☕</strong></p>
  <p><em>Last updated: April 2025</em></p>
</div>
