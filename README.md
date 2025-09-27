 Make a Website Mobile-Friendly Using CSS Media Queries
1.Navigation Menu:
<nav>
  <ul>
    <li><a href="C:\Users\Administrator\Desktop\WP\home4.html">Home</a></li>
    <li><a href="#">Books</a></li>
    <li><a href="#">Authors</a></li>
    <li><a href="#">Contact</a></li>
  </ul>
</nav>
->The <nav> tag defines the navigation bar.
->It uses an unordered list <ul> with list items <li>.
->Each item contains a link <a>.
->The "Home" link currently points to a local file (home4.html), while the other links are placeholders (#).
2.Hero Section:
<header class="hero">
  <h1>Welcome to the Book Store</h1>
  <p>Explore your favorite books anywhere, anytime.</p>
</header>
->This section introduces the page with a heading (<h1>) and a short description (<p>).
->The hero class can be styled in CSS (e.g., background, text alignment).
3.Main Content (Two Columns):
<div class="container">
  <div class="column">
    <h2>Popular Books</h2>
    <p>Discover timeless classics and modern masterpieces in our collection.</p>
    <img src="https://via.placeholder.com/400x250" alt="Books">
  </div>
  <div class="column">
    <h2>About Us</h2>
    <p>We bring readers and authors together through our digital library platform.</p>
    <img src="https://via.placeholder.com/400x250" alt="Library">
  </div>
</div>
->The <div class="container"> groups content into two columns.
->Each <div class="column"> has a heading, a description, and an image.
->Images are currently using placeholder URLs (via.placeholder.com).

4. Footer:
<footer>
  <p>&copy; 2025 Book Store</p>
</footer>
->Defines the footer at the bottom of the page.
->Displays copyright text.

Conclusion:
The given HTML code successfully demonstrates the structure of a responsive book store webpage.
It contains all the essential parts of a modern website, including a navigation menu,
a hero section, main content with two columns, and a footer. By linking an external CSS file, 
the layout can be easily styled and adapted for different screen sizes using media queries, 
ensuring a smooth browsing experience on both desktop and mobile devices.
