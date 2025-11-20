# 🌐 Responsive Website – Desktop, Tablet, Mobile

A fully responsive webpage built using **HTML + CSS**, featuring **three breakpoints**, a **mobile hamburger menu**, **dark/light mode**, **animations**, and a **grid + flex layout**.
This project demonstrates modern responsive design concepts and mobile-first thinking.

---

## 🚀 **Features**

### ✔ Fully Responsive – 3 Layouts

* **Desktop** layout (default)
* **Tablet** view (≤ 992px)
* **Mobile** view (≤ 600px)

### ✔ Mobile Hamburger Menu

* Expands/collapses navigation on small screens
* Smooth fade animation

### ✔ Dark/Light Mode

* One-click theme toggle
* Animates between light and dark color palettes

### ✔ Grid + Flex Layouts

* CSS Grid for cards
* Flexbox for the 3-column layout
* Auto-adjusts for tablet and mobile

### ✔ Smooth Animations

* Fade-in animations for elements
* Smooth layout transitions

### ✔ Responsive Images

* Auto-scales to fit container
* Mobile-friendly with rounded corners

---

## 📁 **Project Structure**

```
/project-folder
│── index.html
│── style.css
└── README.md
```

---

## 🧩 **Technologies Used**

* **HTML5**
* **CSS3**
* **Flexbox & Grid**
* **CSS Media Queries**
* **JavaScript (for menu + theme toggle)**

---

## 📱 **Breakpoints**

| Device Type | Max Width | Behavior                                      |
| ----------- | --------- | --------------------------------------------- |
| Desktop     | > 992px   | Full layout, horizontal navbar, 3 columns     |
| Tablet      | ≤ 992px   | Stacked navbar, 2-column cards, wider spacing |
| Mobile      | ≤ 600px   | Hamburger menu, 1-column cards, compact UI    |

---

## 🛠 **How It Works**

### 1. **Desktop Layout**

* Navbar left/right
* 3-column content
* Grid section with 4 items

### 2. **Tablet Layout (`@media max-width: 992px`)**

* Navbar stacks
* Cards become 2 per row
* Grid switches to 2 columns

### 3. **Mobile Layout (`@media max-width: 600px`)**

* Hamburger replaces navbar links
* Cards stack vertically
* Grid becomes 1 column
* Padding reduces for small screens

---

## 🌙 **Dark/Light Mode**

Toggled using a button in the navbar.
Uses CSS variables:

```css
:root {
   --bg: #121212;
   --text: #ffffff;
}
.light-mode {
   --bg: #f4f4f4;
   --text: #000000;
}
```

---

## 🍔 **Hamburger Menu**

Activated only on mobile screens:

```javascript
hamburger.onclick = () => {
    navLinks.classList.toggle("show");
};
```

CSS controls show/hide with animation.

---

## 🧪 **Testing**

Open Chrome →
Developer Tools →
Device Toolbar →
Choose any device (iPhone, Pixel, iPad).

Check:
✔ Navbar
✔ Grid layout
✔ Flex layout
✔ Theme toggle
✔ Overflow & spacing
✔ Images scaling

---

## 🎯 **Learning Outcomes**

This project demonstrates:

* Media queries
* Mobile-first thinking
* CSS units (%, rem, vw)
* Flexbox + Grid responsiveness
* UI scaling
* Navigation patterns for mobile
* Dark/light theme implementation

---

## 📬 **Author**

Created by **R TAZIM SHERIFF**

