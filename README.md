# 21_NadynChiu_lab2d
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lab 2D - CSS Methods</title>
    <!--We will add a <style> block and <link> tag here later-->
        <link rel="stylesheet" href="style.css">
    <style>
    /* Style the Body */
    body {
        font-family: Arial, sans-serif;
        background-color: #f5f3ff;
        margin: 0;
        padding: 24px;
}

/* Target elements by class name */
.highlight {
 color: #4c1d95;
   background-color: #ede9fe;
   border-left: 4px solid #7c3aed;
   padding: 10px 16px;
   margin: 8px 0;
}

/* This targets the intro paragraph by ID */
#intro {
    background-color: orange;
    color: black;
} 

img {
    border: 2px solid black;
    border-radius: 0%;
}
</style>  
</head>
<body>

<h1 style="color:#065f46; text-align:center; letter-spacing:2px;">
    CSS Methods Page
</h1> 

<p id="intro" style="color:white; background-color:#065f46;
padding:12px; border-radius:6px;">
    This paragraph will be styled with inline CSS.
</p>

<p class="highlight">The paragraph uses internal CSS.</p>
<p class="highlight">So does this one.</p>
<p class="card">This paragraph uses external CSS.</p>
<p><img src="images/AdobeStock_field.jpeg" alt="Image 1" style="border: 5px dotted orangered; width: 40%;"></p>
<p><img src="images/AdobeStock_river.jpeg" alt="Image 2"></p>
<p><img src="images/AdobeStock_sea.jpeg" alt="Image 3"></p>

<h2>Studying in ITE</h2>

<h3>Our Colleges</h3>
<ul>
  <li>College Central</li>
  <li>College East</li>
  <li>College West</li>
</ul>
</body>
</html>
<header>
    <h1>Institute of Technical Education</h1>
    <img src="Images/ITE_banner.jpg" alt="ITE Banner" id="banner">
    <p>The future starts from within</P>
</header>
<nav>
    <ul>
        <li><a href="ITE_AboutUs.html">About Us</a></li>
        <li><a href="ITE_Courses.html">Course</a></li>
        <li><a href="ITE_ContactUs.html">Contact Us</a></li>
    </ul>
</nav>
