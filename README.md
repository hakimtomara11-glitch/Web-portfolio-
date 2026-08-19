
<!DOCTYPE html>

<html>
<head>
   
  <title>My Portfolio</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f8ff;
            margin: 0;
            padding: 0;
        }

        /* Navigation Bar */
        .navbar {
            background-color: #333;
            overflow: hidden;
            text-align: center;
            padding: 10px;
        }
        .navbar a {
            color: white;
            text-decoration: none;
            padding: 14px 20px;
            display: inline-block;
        }
        .navbar a:hover {
            background-color: #575757;
        }

        /* Section Styling */
        h1, h2 {
            color: #333;
        }
        section {
            padding: 20px;
            margin: 20px;
            background-color: #ffffff;
            border-radius: 8px;
            box-shadow: 0px 2px 5px rgba(0,0,0,0.2);
        }

        /* Table Styling */
        table {
            width: 100%;
            border-collapse: collapse;
        }
        table, th, td {
            border: 1px solid #333;
        }
        th {
            background-color: #333;
            color: white;
        }
        td {
            text-align: center;
        }

        /* Footer */
        footer {
            text-align: center;
            background-color: #333;
            color: white;
            padding: 10px;
            margin-top: 20px;
        }
    </style>
</head>
<body>

    <!-- Navigation Menu -->
    <div class="navbar">
        <a href="#home">Home</a>
        <a href="#about">About Me</a>
        <a href="#portfolio">Portfolio</a>
        <a href="#skills">Skills</a>
        <a href="#contact">Contact</a>
    </div>

    <!-- Homepage -->
    <section id="home">
        <h1 align="center">Welcome to My Portfolio</h1>
        <p align="center">Showcasing my skills, projects, and creativity</p>
    </section>

    <!-- About Me -->
    <section id="about">
        <h2>About Me</h2>
        <p>Hello! I am Abdulhakim Tomara, a 1st year student willing to learn about web development and design. 
           This portfolio highlights my journey and projects.</p>
    </section>

    <!-- Portfolio -->
    <section id="portfolio">
        <h2>Portfolio Section</h2>
        <ul>
            <li>Project 1 – Personal Website</li>
            <li>Project 2 – HTML Table Exercise</li>
            <li>Project 3 – Layout Design</li>
        </ul>
    </section>

    <!-- Skills -->
    <section id="skills">
        <h2>Skills & Technologies</h2>
        <table>
            <tr>
                <th>Skill</th>
                <th>Level</th>
            </tr>
            <tr>
                <td>HTML</td>
                <td>Beginner</td>
            </tr>
            <tr>
                <td>Coding</td>
                <td>Beginner</td>
            </tr>
            <tr>
                <td>Microsoft Word</td>
                <td>Intermidate</td>
            </tr>
        </table>
    </section>

    <!-- Contact -->
    <section id="contact">
        <h2>Contact Me</h2>
        <p>Email: hakimtomara11@gmail.com.com</p>
        <p>GitHub: <a href="https://github.com/yourusername">github.com/yourusername</a></p>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 Tomara's Portfolio Website</p>
    </footer>
