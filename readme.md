# 🚀 Coolest Coding Platform Landing Page

A sleek, responsive landing page built with HTML and CSS to showcase a fictional coding platform. Designed with modern layout techniques, adaptive typography, and mobile-first responsiveness.

## 📦 Project Structure
├── index.html ├── style.css └── assets/ └── logo.png └── hero-image.jpg


## 🎯 Features

- **Responsive Navigation Bar**  
  Includes logo, navigation links, and a signup button. Collapses into a hamburger icon on smaller screens.

- **Hero Section**  
  Bold headline with highlighted keywords, descriptive paragraph, and a call-to-action button.

- **Split Layout**  
  Left side contains text content, right side displays a full-height image.

- **Mobile Optimization**  
  Layout stacks vertically on screens smaller than 600px. Font sizes and spacing adjust for readability.

## 🛠️ Technologies Used

- **HTML5** – Semantic structure
- **CSS3** – Flexbox layout, media queries, custom styling
- **Remix Icon** – For responsive menu icon

## 📱 Responsive Behavior

| Screen Width | Layout Behavior |
|--------------|-----------------|
| > 600px      | Horizontal split layout with full nav |
| ≤ 600px      | Vertical stacking, hidden nav links, visible hamburger icon |

## 🧠 Developer Notes

- `box-sizing: border-box` ensures consistent sizing across elements.
- `calc()` used to dynamically adjust content height based on navbar.
- Flexbox enables clean alignment and spacing.
- Overflow issues resolved with `min-height: 100vh` and `overflow-x: hidden`.

## 🚧 Future Enhancements

- Add interactive mobile menu toggle
- Integrate real signup/login functionality
- Animate button hover and transitions
- Improve accessibility with ARIA roles and keyboard navigation

## 📸 Preview

![Landing Page Screenshot](./image.png)

