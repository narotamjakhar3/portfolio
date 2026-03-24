# Narotam - Personal Portfolio Website

Welcome to my personal portfolio repository! This is a fully responsive, modern single-page portfolio website designed to showcase my skills, projects, and professional background.

## 🚀 Features

-   **Modern UI/UX:** Sleek dark mode design with vibrant glassmorphism accents.
-   **Fully Responsive:** Seamless layout adjustments across desktop, tablet, and mobile devices.
-   **Smooth Scrolling & Animations:** Custom scroll-reveal animations using the Intersection Observer API.
-   **Single File Architecture:** All HTML, CSS, and JavaScript are optimized into a single `index.html` file for zero-delay loading and easy deployment.
-   **Project Showcase:** Dedicated section to highlight featured projects and technical stacks.
-   **Interactive Navigation:** Sticky navbar that highlights your current section as you scroll.

## 🛠️ Technology Stack

-   **HTML5:** Semantic structure and content.
-   **Vanilla CSS3:** Custom variables, Flexbox/Grid layouts, and keyframe animations.
-   **Vanilla JavaScript:** DOM manipulation, scroll tracking, and mobile menu toggling.
-   **FontAwesome:** Scalable vector icons.
-   **Google Fonts:** Utilizing 'Inter' and 'Outfit' for premium typography.

## 📂 Project Structure

```
portfolio/
├── index.html       # The main application file containing all structure, styling, and logic
├── profile.jpeg     # Profile picture used in the Hero section
└── README.md        # Project documentation
```

## 💻 Getting Started

There is no complex build process required to run this portfolio.

1.  Clone the repository or download the files.
2.  Ensure `index.html` and your profile image (`profile.jpeg`) are in the same directory.
3.  Double-click `index.html` to open it in your preferred web browser.

## 🎨 Customization Guide

If you wish to fork this and make it your own:
-   **Colors:** Modify the CSS variables inside the `:root` pseudo-class (around line 18) to change the color scheme (`--bg-color`, `--accent-primary`, etc.).
-   **Resume Link:** Update the `href="#"` attribute on the "**Download CV**" button in the Hero section to link to your actual PDF resume.
-   **Images:** Replace `profile.jpeg` with your own photo to update the hero section image.
-   **Contact Form:** The contact form currently simulates a message being sent. You can link this up to a service like Formspree or EmailJS by updating the JavaScript block at the bottom of the file.

---
*Coded with modern web technologies.*
