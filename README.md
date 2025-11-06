[Uploading index.html…]()
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AL-NAHDHWA PRE AND PRIMARY SCHOOL</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f8ff;
            margin: 0;
            padding: 0;
        }
        header {
            background-color: #2e8b57;
            color: white;
            text-align: center;
            padding: 20px;
        }
        header img {
            width: 100px;
            border-radius: 50%;
            margin-bottom: 10px;
        }
        main {
            padding: 20px;
            max-width: 900px;
            margin: auto;
        }
        h1, h2 {
            color: #2e8b57;
        }
        p {
            font-size: 18px;
        }
        a {
            color: #1e90ff;
        }
        ul {
            font-size: 17px;
        }
        img {
            border-radius: 10px;
        }
        .gallery {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 15px;
        }
        .gallery img {
            width: 250px;
            height: 180px;
            object-fit: cover;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        form {
            background-color: #e6f2ff;
            padding: 15px;
            border-radius: 8px;
        }
        input[type="text"], input[type="submit"] {
            padding: 8px;
            margin-top: 5px;
        }
        input[type="submit"] {
            background-color: #2e8b57;
            color: white;
            border: none;
            cursor: pointer;
        }
        input[type="submit"]:hover {
            background-color: #45a049;
        }
        footer {
            background-color: #2e8b57;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 30px;
        }
        nav {
            background-color:#333;
            text-align:center;
            padding:10px;
        }
        nav a {
            color:white;
            text-decoration:none;
            margin:15px;
            font-size: 18px;
            transition: color 0.2s;
        }
        nav a:hover {
            color: #FFD700;
        }
    </style>
</head>
<body>
    <header>
        <!-- Replace 'images/logo.jpg' with your logo's correct path -->
        <img src="images/logo.jpg" alt="AL-NAHDHWA School Logo">
        <h1>AL-NAHDHWA PRE AND PRIMARY SCHOOL</h1>
        <p>Education is the best inheritance</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
    </nav>

    <main>
        <section id="home">
            <h2>Welcome to Our Page</h2>
            <p>Here we believe education is the best inheritance for every child.</p>
            
            <h2>We Offer the Following for Your Child</h2>
            <ul>
                <li>Quran & Hadith Studies</li>
                <li>All Environmental Subjects</li>
                <li>Islamic Religious Teachings</li>
            </ul>
        </section>

        <section id="gallery">
            <h2>Our School Gallery</h2>
            <div class="gallery">
                <!-- Update these paths to your actual images -->
                <img src="images/classroom.jpg" alt="Classroom Environment">
                <img src="images/playground.jpg" alt="School Playground">
                <img src="images/students.jpg" alt="Happy Students">
            </div>
        </section>

        <section>
            <h2>Useful Link</h2>
            <p>Visit <a href="https://www.google.com" target="_blank" rel="noopener noreferrer">Google</a> to search anything you want!</p>
        </section>

        <section id="contact">
            <h2>Contact Us</h2>
            <form action="#" method="post">
                <label for="name">Name:</label><br>
                <input type="text" id="name" name="name" placeholder="Enter your name" required><br><br>
                <input type="submit" value="Submit">
            </form>
        </section>
    </main>

    <footer>
        &copy; 2025 AL-NAHDHWA PRE AND PRIMARY SCHOOL | All Rights Reserved
    </footer>
</body>
</html>
