# 🐱 Basic Cats Website Assignment

## 📖 Description

You will create a **Basic Cats Website** with 3 pages:

- **Home**
- **About**
- **Galleries**

All pages will be linked together with a navigation bar.  
The **navigation is already styled** for you — your main task is to:

- Add content to each page
- **Design and style ONLY the Home page** (`index.html`)

You will also use **cat images from Unsplash** for the Home page.

---

## 🧩 What You Will Do

1. Create 3 HTML files:

      - `index.html` → Home page (to be fully styled)
      - `about.html` → About page (text only, nav already styled)
      - `galleries.html` → Galleries page (text only, nav already styled)

2. Use the same **navigation bar** on all pages.  
   The navigation will have links to:

      - Home
      - About
      - Galleries

3. On the **Home page**:

      - Add a heading: **"Welcome to Cat World"**
      - Add a short paragraph introducing the site
      - Add **3 cat images** from [Unsplash Cats Search](https://unsplash.com/s/photos/cat) right-click on an image and save the image

      - Style the Home page using `style.css`

4. The **About page** should:

      - Have a heading and short paragraph about cats
      - Use only the navigation style (no extra design work needed)
	  
5. The **Galleries page** should:
      - Have a heading called Our Cat Gallery
      - use 10 cat images from [Unsplash Cats Search](https://unsplash.com/s/photos/cat)

---

## These are starting code snippets You can use

---

## 📜 Starter Code

### 1️⃣ index.html (Home Page)

```html
<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<title>Cat World - Home</title>
		<link rel="stylesheet" href="index.css" />
		<link rel="stylesheet" href="style.css" />
	</head>
	<body>
		<nav>
			<ul>
				<li><a href="index.html" class="active">Home</a></li>
				<li><a href="about.html">About</a></li>
				<li><a href="galleries.html">Galleries</a></li>
			</ul>
		</nav>
	</body>
</html>
<!--About Page  -->

<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<title>Cat World - About</title>
		<link rel="stylesheet" href="index.css" />
	</head>
	<body>
		<nav>
			<ul>
				<li><a href="index.html">Home</a></li>
				<li><a href="about.html" class="active">About</a></li>
				<li><a href="galleries.html">Galleries</a></li>
			</ul>
		</nav>
	</body>
</html>
```

<!-- Gallery Page -->

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Cat World - Galleries</title>
  <link rel="stylesheet" href="index.css" />
</head>
<body>
  <nav>
    <ul>
      <li><a href="index.html">Home</a></li>
      <li><a href="about.html">About</a></li>
      <li><a href="galleries.html" class="active">Galleries</a></li>
    </ul>
  </nav>

</body>
</html>

```css
/* Navigation Bar */
nav {
	background-color: #ff6600;
	padding: 10px 0;
}

nav ul {
	list-style: none;
	display: flex;
	justify-content: center;
	margin: 0;
	padding: 0;
}

nav li {
	margin: 0 15px;
}

nav a {
	color: white;
	text-decoration: none;
	font-weight: bold;
	font-size: 18px;
}

nav a.active,
nav a:hover {
	text-decoration: underline;
}
```
