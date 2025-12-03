# CSS--Tooltip
CSS Tooltip Navigation – README
📌 Overview

This project demonstrates a simple and clean CSS-only tooltip navigation menu.
When the user hovers over each navigation link (Home, Projects, Blog), a tooltip appears above it using pure CSS — no JavaScript required.

This is a great beginner-friendly project to practice positioning, hover effects, and styling tooltips.

🗂 Project Structure
project-folder/
│
├── index.html
├── styles.css
└── /images (optional)

🚀 Features

Pure CSS-only tooltips (no JS)

Simple and clean UI

Hover effects for each navigation link

Custom tooltip text for each item

Fully customizable styles

Responsive-friendly layout

🧩 Technologies Used

HTML5

CSS3

Positioning

Hover pseudo-class

Flexbox alignment

🧱 How It Works
🔹 HTML

Each <a> tag contains:

The tooltip text wrapped inside a <span>

The visible link text (Home, Projects, Blog)

Example:

<a href="#"><span class="hover-text1">This is Home</span>Home</a>

🔹 CSS

The tooltip <span> elements are initially hidden using:

display: none;


On hover, their respective tooltip becomes visible:

a:hover .hover-text1 { display: block; }


Absolute positioning is used to place tooltips above the text

Flexbox centers the navigation container

Spacing and padding ensure better readability

📱 Responsive Behavior

The container remains centered on all screen sizes

Tooltip positioning can be adjusted for smaller screens (optional)

🧪 How to Use

Download or copy the project files

Open index.html in your browser

Hover over the links to see the tooltips

Modify tooltip text or styling in styles.css to customize it

✨ Customization Ideas

Change the tooltip animation (fade-in, slide-in, zoom)

Add icons next to navigation links

Add transition effects for smoother appearance

Make tooltip follow cursor

Style it with gradients or modern colors

🙌 Credits

Created using HTML + CSS with a focus on simplicity and learning hover interactions.
