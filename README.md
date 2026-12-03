# badugupremprem.github.io
My Robotics Portfolio

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>PREM | Robotics & Automation</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

:root {
    --black: #050505;
    --card: #111111;
    --gold: #d4af37;
    --white: #ffffff;
    --gray: #bbbbbb;
}

body {
    background: var(--black);
    color: var(--white);
    font-family: 'Segoe UI', Arial, sans-serif;
}

/* NAVBAR */

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background: #080808;
    border-bottom: 1px solid #80651e;
    position: sticky;
    top: 0;
    z-index: 100;
}

.logo {
    font-size: 28px;
    font-weight: bold;
    color: var(--gold);
    letter-spacing: 4px;
}

nav .links {
    display: flex;
    gap: 25px;
}

nav a {
    text-decoration: none;
    color: white;
    transition: 0.3s;
}

nav a:hover {
    color: var(--gold);
}

/* HERO */

.hero {
    min-height: 90vh;
    padding: 80px 10%;
    display: grid;
    grid-template-columns: 1.1fr 0.9fr;
    align-items: center;
    gap: 45px;
}

.hero-content .welcome {
    color: var(--gold);
    letter-spacing: 4px;
    font-size: 14px;
}

.hero h1 {
    font-size: clamp(55px, 8vw, 90px);
    margin: 20px 0;
}

.hero h1 span {
    color: var(--gold);
}

.hero h2 {
    color: var(--gold);
    font-size: 27px;
    margin-bottom: 20px;
}

.hero p {
    color: var(--gray);
    line-height: 1.8;
    font-size: 17px;
}

.hero-image img {
    width: 100%;
    max-height: 480px;
    object-fit: cover;
    border-radius: 15px;
    border: 2px solid var(--gold);
    box-shadow: 0 0 35px #d4af3730;
}

.btn {
    display: inline-block;
    padding: 14px 28px;
    margin-top: 30px;
    background: var(--gold);
    color: black;
    text-decoration: none;
    font-weight: bold;
    border-radius: 5px;
    transition: 0.3s;
}

.btn:hover {
    background: white;
    transform: translateY(-4px);
}

/* COMMON SECTIONS */

section {
    padding: 85px 10%;
}

.section-title {
    color: var(--gold);
    font-size: 36px;
    margin-bottom: 35px;
    text-align: center;
}

.section-subtitle {
    color: var(--gray);
    text-align: center;
    margin-top: -20px;
    margin-bottom: 35px;
}

section p {
    color: var(--gray);
    line-height: 1.8;
}

/* ABOUT */

.about-container {
    display: grid;
    grid-template-columns: 260px 1fr;
    gap: 45px;
    align-items: center;
}

.profile-image img {
    width: 100%;
    height: 300px;
    object-fit: cover;
    border-radius: 12px;
    border: 2px solid var(--gold);
}

.about-text h3 {
    color: var(--gold);
    font-size: 25px;
    margin-bottom: 15px;
}

/* SKILLS */

.skills {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 15px;
}

.skill {
    padding: 14px 24px;
    border: 1px solid var(--gold);
    color: white;
    border-radius: 6px;
    background: #101010;
    transition: 0.3s;
}

.skill:hover {
    background: var(--gold);
    color: black;
}

/* PROJECTS */

.projects {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(260px, 1fr));
    gap: 30px;
}

.card {
    background: var(--card);
    border: 1px solid #70591e;
    border-radius: 12px;
    overflow: hidden;
    transition: 0.35s;
}

.card:hover {
    transform: translateY(-9px);
    border-color: var(--gold);
    box-shadow: 0 10px 30px #d4af3725;
}

.card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
    display: block;
    transition: 0.4s;
}

.card:hover img {
    transform: scale(1.05);
}

.card-content {
    padding: 24px;
}

.card h3 {
    color: var(--gold);
    margin-bottom: 12px;
    font-size: 21px;
}

.card p {
    font-size: 15px;
}

.project-link {
    display: inline-block;
    margin-top: 18px;
    color: var(--gold);
    text-decoration: none;
}

.project-link:hover {
    color: white;
}

/* EDUCATION */

.education-card {
    background: var(--card);
    border-left: 3px solid var(--gold);
    padding: 25px;
    max-width: 650px;
    margin: auto;
}

.education-card h3 {
    color: var(--gold);
    margin-bottom: 12px;
}

/* CONTACT */

.contact {
    text-align: center;
}

.contact p {
    margin: 12px 0;
}

.contact a {
    color: var(--gold);
    text-decoration: none;
}

.contact a:hover {
    color: white;
}

/* FOOTER */

footer {
    padding: 28px;
    text-align: center;
    background: #090909;
    border-top: 1px solid #70591e;
    color: var(--gold);
}

/* MOBILE RESPONSIVE */

@media(max-width: 768px) {

    nav {
        flex-direction: column;
        gap: 18px;
    }

    nav .links {
        flex-wrap: wrap;
        justify-content: center;
        gap: 15px;
    }

    .hero {
        grid-template-columns: 1fr;
        padding-top: 55px;
    }

    .hero-image {
        max-width: 500px;
    }

    .about-container {
        grid-template-columns: 1fr;
    }

    .profile-image {
        max-width: 270px;
    }

    section {
        padding: 65px 7%;
    }
}
</style>
</head>

<body>

<!-- NAVIGATION -->

<nav>
    <div class="logo">PREM.</div>

    <div class="links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#education">Education</a>
        <a href="#contact">Contact</a>
    </div>
</nav>


<!-- HOME SECTION -->

<section class="hero" id="home">

    <div class="hero-content">

        <p class="welcome">WELCOME TO MY PORTFOLIO</p>

        <h1>I'm <span>PREM</span></h1>

        <h2>Robotics & Automation Student</h2>

        <p>
            Passionate about robotics, intelligent machines,
            automation and future technologies.

            Exploring innovative ideas and turning
            engineering concepts into reality.
        </p>

        <a href="#projects" class="btn">
            Explore My Projects
        </a>

    </div>

    <div class="hero-image">
        <img
        src="https://images.unsplash.com/photo-1485827404703-89b55fcc595e?auto=format&fit=crop&w=900&q=85"
        alt="Futuristic robot">
    </div>

</section>


<!-- ABOUT SECTION -->

<section id="about">

    <h2 class="section-title">ABOUT ME</h2>

    <div class="about-container">

        <div class="profile-image">
            <img
            src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=600&q=85"
            alt="Profile placeholder">
        </div>

        <div class="about-text">

            <h3>Who Am I?</h3>

            <p>
                Hello! I'm Prem, a first-year B.Tech student
                in Robotics and Automation at Lovely
                Professional University.

                <br><br>

                I am interested in robotic systems,
                embedded electronics, artificial intelligence
                and automation technologies.

                <br><br>

                My goal is to develop innovative robotic
                solutions that can solve real-world problems.
                I believe in learning through practical
                projects, creativity and continuous improvement.
            </p>

        </div>

    </div>

</section>


<!-- SKILLS SECTION -->

<section id="skills">

    <h2 class="section-title">MY SKILLS</h2>

    <p class="section-subtitle">
        Technologies and tools I am learning and exploring
    </p>

    <div class="skills">

        <div class="skill">C Programming</div>
        <div class="skill">Arduino IDE</div>
        <div class="skill">Robotics</div>
        <div class="skill">Sensors</div>
        <div class="skill">Servo Motors</div>
        <div class="skill">Embedded Systems</div>
        <div class="skill">Circuit Simulation</div>
        <div class="skill">HTML & CSS</div>

    </div>

</section>


<!-- PROJECTS SECTION -->

<section id="projects">

    <h2 class="section-title">MY PROJECTS</h2>

    <p class="section-subtitle">
        Exploring ideas through practical engineering
    </p>

    <div class="projects">


        <!-- PROJECT 1 -->

        <div class="card">

            <img
            src="https://images.unsplash.com/photo-1581092160562-40aa08e78837?auto=format&fit=crop&w=900&q=85"
            alt="Electronics engineering project">

            <div class="card-content">

                <h3>Wearable Robotic Finger</h3>

                <p>
                    A wearable flex sensor-based robotic
                    finger using Arduino Nano and servo motor
                    to reproduce finger bending movements.
                </p>

                <a href="#contact" class="project-link">
                    Project Details →
                </a>

            </div>

        </div>


        <!-- PROJECT 2 -->

        <div class="card">

            <img
            src="https://images.unsplash.com/photo-1581092580497-e0d23cbdf1dc?auto=format&fit=crop&w=900&q=85"
            alt="Robotics engineering">

            <div class="card-content">

                <h3>Bomb Detection Robot</h3>

                <p>
                    A robotics project focused on exploring
                    hazardous environments using a remotely
                    operated robotic system.
                </p>

                <a href="#contact" class="project-link">
                    Project Details →
                </a>

            </div>

        </div>


        <!-- PROJECT 3 -->

        <div class="card">

            <img
            src="https://images.unsplash.com/photo-1565043666747-69f6646db940?auto=format&fit=crop&w=900&q=85"
            alt="Industrial automation">

            <div class="card-content">

                <h3>Autonomous Mobile Robot</h3>

                <p>
                    Exploring autonomous navigation and
                    distributed fleet coordination for
                    intelligent warehouse automation.
                </p>

                <a href="#contact" class="project-link">
                    Project Details →
                </a>

            </div>

        </div>

    </div>

</section>


<!-- EDUCATION SECTION -->

<section id="education">

    <h2 class="section-title">EDUCATION</h2>

    <div class="education-card">

        <h3>B.Tech – Robotics and Automation</h3>

        <p>
            Lovely Professional University (LPU)
            <br>
            First Year
            <br>
            2026 – Present
        </p>

    </div>

</section>


<!-- CONTACT SECTION -->

<section id="contact" class="contact">

    <h2 class="section-title">CONTACT ME</h2>

    <p>Let's connect and create something innovative.</p>

    <p>
        Email:
        <a href="mailto:YOUR_EMAIL@gmail.com">
            YOUR_EMAIL@gmail.com
        </a>
    </p>

    <p>
        GitHub:
        <a href="https://github.com/YOUR_USERNAME">
            github.com/YOUR_USERNAME
        </a>
    </p>

    <p>
        LinkedIn:
        <a href="https://www.linkedin.com/" target="_blank">
            Connect with me
        </a>
    </p>

</section>


<!-- FOOTER -->

<footer>

    <p>
        © 2026 PREM | Robotics & Automation
    </p>

    <p>
        Designed with Passion & Innovation
    </p>

</footer>

</body>
</html>
