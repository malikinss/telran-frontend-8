# Homework 8 – Bootstrap Adaptive Layout

## Task Definition

The goal of this homework is to create a **responsive web page layout** using the **Bootstrap 5 grid system**.

The layout must adapt to different screen sizes according to the provided design reference:  
`bootstrap-adaptive-layout.png`.

---

## 📝 Description

This project demonstrates how to build a **responsive layout using Bootstrap 5**.

The page contains several colored blocks that automatically change their width and arrangement depending on the **screen size (Bootstrap breakpoints)**.

The layout is implemented using:

- Bootstrap **container**
- Bootstrap **grid system (rows and columns)**
- Responsive **column breakpoints**
- Custom **CSS styling** for visual clarity

---

## Layout Reference

![Bootstrap Adaptive Layout](bootstrap-adaptive-layout.png)

## 📁 Project Structure

```

/
├─ index.html
└─ CSS
    └─ homeworks.css

```

---

## 🎯 Purpose

The homework focuses on practicing:

1. **Bootstrap Grid System** – creating layouts using rows and columns.
2. **Responsive Design** – adapting UI elements to different screen sizes.
3. **Bootstrap Breakpoints** – using `sm`, `md`, and `xl` responsive classes.
4. **Combining Bootstrap and Custom CSS** – using framework utilities while applying custom styling.

---

## 📐 Layout Behavior

The layout changes depending on the **screen width**.

### Extra Small Screens (`xs > 0`)

```
1
2
3
4
5
```

Classes used:

```
None
```

---

### Small Screens (`sm ≥ 576px`)

```
1 | 2
3 | 4
  5
```

Classes used:

```
col-sm-6
col-sm-12
```

---

### Medium Screens (`md ≥ 768px`)

```
1 | 2 | 3
  4 | 5
```

Classes used:

```
col-md-4
col-md-6
```

---

### Extra Large Screens (`xl ≥ 1200px`)

```
1 | 2 | 3 | 4 | 5
```

Classes used:

```
col-xl
```

Each block automatically takes **equal width**.

---

## 🎨 Styling

Custom CSS is used only for **visual styling**.

Example:

```css
.box {
	padding: 2rem;
	font-size: 2rem;
	font-weight: bold;
	border: 1px solid black;
}
```

Each block has a different color:

- `.red`
- `.orange`
- `.yellow`
- `.green`
- `.blue`

This helps visually demonstrate how the grid changes across screen sizes.

---

## ▶️ How to Run

1. Open `index.html` in a web browser.
2. Resize the browser window.
3. Observe how the blocks rearrange based on **Bootstrap breakpoints**.

---

## ✅ Dependencies

- **Bootstrap 5** (via CDN)

```html
<link
	href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
	rel="stylesheet"
/>
```

No additional libraries are required.

---

## 📊 Project Status

**Status:** ✅ Completed

Implemented features:

- Bootstrap grid layout
- Fully responsive design
- Multiple breakpoints (`sm`, `md`, `xl`)
- Custom CSS styling for demonstration

---

## 📄 License

MIT License

---

## 🧮 Conclusion

This homework demonstrates how to use the **Bootstrap Grid System** to build a responsive layout that adapts to different screen sizes.

Key concepts practiced:

- Using **Bootstrap containers, rows, and columns**
- Applying **responsive breakpoints** (`sm`, `md`, `xl`)
- Creating **adaptive layouts without complex CSS**
- Combining **Bootstrap utilities with custom styling**

The result is a simple but clear example of how frameworks like **Bootstrap simplify the creation of responsive web interfaces**.

---

Made with ❤️ using **HTML + CSS + Bootstrap** by **Sam Malikin**
