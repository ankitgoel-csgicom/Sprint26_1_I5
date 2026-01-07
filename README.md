# Sprint Report - Customer India 26.1 I5

An interactive, modern sprint report webpage with beautiful UI, animations, and comprehensive velocity analysis.

## 📁 Project Structure

```
├── index.html                      # Main HTML file
├── styles.css                      # All CSS styles and animations
├── script.js                       # JavaScript functionality
├── ASC.png                         # Logo image
├── Burndown26.1.I5.png             # Burndown chart
├── DefectMovedToOthers26.1.I5.png  # Defects moved chart
└── README.md                       # This file
```

## 🚀 Deploying to GitHub Pages

### Method 1: Using GitHub Web Interface

1. **Create a new repository on GitHub**
   - Go to [GitHub](https://github.com) and sign in
   - Click the "+" icon in the top right and select "New repository"
   - Name your repository (e.g., `sprint-report-26-1-i5`)
   - Make it Public
   - Don't initialize with README (we already have files)
   - Click "Create repository"

2. **Upload your files**
   - On the repository page, click "uploading an existing file"
   - Drag and drop these files:
     - `index.html`
     - `styles.css`
     - `script.js`
     - `README.md`
     - `ASC.png`
     - `Burndown26.1.I5.png`
     - `DefectMovedToOthers26.1.I5.png`
   - Click "Commit changes"

3. **Enable GitHub Pages**
   - Go to your repository Settings
   - Scroll down to "Pages" in the left sidebar
   - Under "Source", select "Deploy from a branch"
   - Select branch: `main` (or `master`)
   - Select folder: `/ (root)`
   - Click "Save"

4. **Access your site**
   - Wait 1-2 minutes for deployment
   - Your site will be available at: `https://yourusername.github.io/sprint-report-26-1-i5/`

### Method 2: Using Git Command Line

1. **Initialize git repository**
   ```bash
   git init
   git add index.html styles.css script.js README.md ASC.png Burndown26.1.I5.png DefectMovedToOthers26.1.I5.png
   git commit -m "Initial commit: Sprint Report 26.1 I5"
   ```

2. **Connect to GitHub**
   ```bash
   git remote add origin https://github.com/yourusername/sprint-report-26-1-i5.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages** (follow step 3 from Method 1)

## ✨ Features

### 7 Interactive Slides:
1. **📊 Sprint Stats** - Complete statistics for I5 (24 SP committed, 17 delivered)
2. **📈 Burndown Chart** - Visual burndown chart for the sprint
3. **🔄 Defects Moved** - Items moved to other teams after triage
4. **⚡ Velocity Chart** - Complete I1-I5 comparison with visual bar charts
5. **📉 Trends** - Performance trends with declining velocity analysis
6. **📝 Major Stories** - Production defects and major features
7. **🏆 Wall of Fame** - 11 team recognitions + AI Corner alert

### Key Features:
- ✨ Beautiful gradient animations
- 📱 Fully responsive design
- ⌨️ Keyboard navigation (Arrow keys)
- 🎨 Modern UI with hover effects
- 🚀 Fast loading and smooth transitions
- 📊 Embedded sprint charts and velocity metrics
- 📈 Visual bar charts for performance tracking
- 🏢 ASC logo in header
- 🔍 Detailed velocity trend analysis with predictions

## 🎮 Usage

### Navigation:
- Click the navigation buttons at the top
- Use **Arrow Left/Right** keys to navigate between slides
- Scroll to view more content on each slide
- All sprint data, charts, and images are embedded and ready to view

## 🛠️ Customization

### To modify the content:
1. Edit `index.html` for content changes
2. Edit `styles.css` for styling changes
3. Edit `script.js` for functionality changes

### To change colors:
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #7c3aed;
    /* ... more variables */
}
```

## 📊 Sprint Information

- **Sprint**: Customer India – 26.1 I5
- **Period**: 24/Dec/25 - 07/Jan/26
- **Commitment**: 24 Story Points
- **Delivered**: 17 Story Points
- **Success Rate**: 70.83%
- **Carryover**: 7 SP (Development and Testing)

### Defect Load:
- Production Defects: 6
- Service Requests: 2
- Development Defects: 2
- Deployments: 1 (CNS in STG3)
- Defects Moved to Others: 5

### Velocity Trend (I1-I5):
- I1: 30 SP average (97% delivery)
- I2: 33 SP average (95% delivery)
- I3: 32 SP average (91% delivery)
- I4: 31 SP average (88% delivery)
- I5: 29 SP average (71% delivery) ⚠️ Declining

## 🌟 Team Achievements

### Special Recognition:
- **Nikhil** - ASCFTR-10019 fixes and Quote/Tax APIs
- **Pavan** - Workbench failures deep dive
- **Suraj** - Multiple solution experiments and defect triaging
- **Ambika** - UBS delivery on time
- **Harshita, Pravar, Parthiban** - Team support and 3 E2E features
- **Pravar** - Outstanding growth journey (DDs → PDs → Stories → E2E)

### ⚠️ AI Corner Alert:
Team became passive users of AI tools - need attention and re-engagement!

## 📝 License

This project is created for internal sprint reporting purposes.

## 🤝 Support

For any issues or questions, please contact your team lead.

---

Made with ❤️ using HTML, CSS, and JavaScript
