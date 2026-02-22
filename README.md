# portfolio[index.html](https://github.com/user-attachments/files/25470465/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shari Punnisa | Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>

:root{
  --bg:#0b0f16;
  --card:#0f1629;
  --accent:#2563eb;
  --text:#e5e7eb;
  --muted:#9ca3af;
  --border:rgba(37,99,235,0.35);
}

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:'Poppins',sans-serif;
}

html{scroll-behavior:smooth;}

body{
  background:radial-gradient(circle at center,#1a1f2e 0%,#0b0f16 70%);
  color:var(--text);
}

a{text-decoration:none;color:inherit}

.section-box{
  background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(0,0,0,0.2));
  border:1px solid var(--border);
  border-radius:24px;
  padding:60px;
  box-shadow:0 0 30px rgba(37,99,235,0.08);
  margin:60px 80px;
}

nav{
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:20px 60px;
  position:sticky;
  top:0;
  background:rgba(11,15,22,0.9);
  backdrop-filter:blur(10px);
  z-index:10;
}

.logo{
  display:flex;
  align-items:center;
  gap:10px;
  font-weight:700;
}

.logo span{
  background:var(--accent);
  color:#000;
  padding:8px 10px;
  border-radius:10px;
}

nav ul{
  list-style:none;
  display:flex;
  gap:25px;
}

nav ul li a{
  color:var(--muted);
  padding:8px 14px;
  border-radius:10px;
  transition:0.3s;
}

nav ul li a:hover{
  color:#000;
  background:var(--accent);
  box-shadow:0 0 15px var(--accent);
}

.hero{
  min-height:100vh;
  display:grid;
  grid-template-columns:1.2fr 1fr;
  align-items:center;
  padding:60px;
  gap:40px;
}

.hero h1{
  font-size:56px;
}

.hero h1 span{
  color:var(--accent);
}

.role{
  margin:20px 0;
  color:var(--muted);
}

.btns{
  display:flex;
  gap:15px;
}

.btn{
  padding:12px 26px;
  border-radius:12px;
  font-weight:600;
  transition:0.3s;
}

.primary{
  background:var(--accent);
  color:#000;
}

.primary:hover{
  box-shadow:0 0 20px var(--accent);
}

.outline{
  border:1px solid var(--accent);
  color:var(--accent);
}

.outline:hover{
  background:var(--accent);
  color:#000;
  box-shadow:0 0 20px var(--accent);
}

.hero img{
  width:100%;
  max-width:380px;
  height:500px;
  object-fit:cover;
  border-radius:22px;
  border:2px solid var(--border);
  box-shadow:0 0 40px rgba(37,99,235,0.15);
}

h2{
  text-align:center;
  font-size:38px;
  color:var(--accent);
  margin-bottom:40px;
}

.about-text{
  color:var(--muted);
  line-height:1.8;
  text-align:center;
}

.timeline{
  display:flex;
  flex-direction:column;
  gap:30px;
}

.edu{
  background:var(--card);
  border:1px solid var(--border);
  border-radius:18px;
  padding:22px;
}

.edu span{
  color:var(--accent);
  font-weight:600;
}

.skills{
  display:flex;
  gap:15px;
  flex-wrap:wrap;
  justify-content:center;
}

.skill{
  padding:14px 26px;
  border-radius:999px;
  border:1px solid var(--border);
  background:var(--card);
}

.projects{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
  gap:25px;
}

.project{
  background:var(--card);
  border:1px solid var(--border);
  border-radius:20px;
  padding:25px;
}

.badge{
  background:#0f172a;
  color:var(--accent);
  font-size:12px;
  padding:6px 12px;
  border-radius:999px;
}

.contact-wrap{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:30px;
}

.form,.direct{
  background:var(--card);
  border:1px solid var(--border);
  border-radius:22px;
  padding:30px;
}

input,textarea{
  width:100%;
  margin-top:15px;
  padding:14px;
  border-radius:12px;
  background:#0b1220;
  border:1px solid var(--border);
  color:#fff;
}

textarea{
  height:120px;
}

.send{
  margin-top:20px;
  width:100%;
  background:var(--accent);
  color:#000;
  border:none;
  padding:14px;
  border-radius:12px;
  font-weight:600;
}

.direct a{
  display:block;
  margin:18px 0;
  color:var(--muted);
}

.direct a:hover{
  color:var(--accent);
}

footer{
  text-align:center;
  padding:30px;
  color:var(--muted);
}

@media(max-width:900px){
  .hero{
    grid-template-columns:1fr;
    text-align:center;
  }
  .section-box{
    margin:30px;
  }
  .contact-wrap{
    grid-template-columns:1fr;
  }
}

</style>
</head>

<body>

<nav>
  <div class="logo"><span>SP</span> SHARI PUNNISA</div>
  <ul>
    <li><a href="#about">About</a></li>
    <li><a href="#education">Education</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<div class="hero">
  <div>
    <h1>Hello, I'm <span>Shari Punnisa</span></h1>
    <p class="role">B.Tech Student | Aspiring Software Developer</p>
    <p class="role">
      Passionate about programming, problem-solving and building strong foundations in Computer Science.
    </p>
    <div class="btns">
      <a class="btn primary" href="#contact">Contact Me</a>
      <a class="btn outline" href="#projects">View Projects</a>
    </div>
  </div>

  <img src="profile.jpg.jpeg" alt="Shari Punnisa">
</div>

<section class="section-box" id="about">
  <h2>About Me</h2>
  <div class="about-text">
    I am currently pursuing my Bachelor of Technology (B.Tech) degree.
    I continuously improve my skills through academic projects and by practicing
    Data Structures and Algorithms.
  </div>
</section>

<section class="section-box" id="education">
  <h2>Education</h2>
  <div class="timeline">
    <div class="edu">
      <span>2024 – Present</span>
      <h3>SR University</h3>
      <p>B.Tech (2nd Year)</p>
    </div>
    <div class="edu">
      <span>2022 – 2024</span>
      <h3>SR Junior College</h3>
      <p>Intermediate (MPC)</p>
    </div>
    <div class="edu">
      <span>Up to 2022</span>
      <h3>SR Digi School</h3>
      <p>SSC</p>
    </div>
  </div>
</section>

<section class="section-box" id="skills">
  <h2>Skills</h2>
  <div class="skills">
    <div class="skill">C</div>
    <div class="skill">Python</div>
    <div class="skill">HTML</div>
    <div class="skill">CSS</div>
    <div class="skill">JavaScript</div>
    <div class="skill">Data Structures</div>
    <div class="skill">Algorithms</div>
  </div>
</section>

<section class="section-box" id="projects">
  <h2>Projects</h2>
  <div class="projects">
    <div class="project">
      <span class="badge">Featured</span>
      <h3>Movie Ticket Booking System</h3>
      <p>
        Developed a C-based Movie Ticket Booking System that allows users to
        book tickets, select seats, and manage booking details using file handling.
      </p>
    </div>
  </div>
</section>

<section class="section-box" id="contact">
  <h2>Contact Me</h2>
  <div class="contact-wrap">
    <div class="form">
      <input placeholder="Your Name">
      <input placeholder="Your Email">
      <textarea placeholder="Your Message"></textarea>
      <button class="send">Send Message</button>
    </div>
    <div class="direct">
      <a href="tel:+916281565490">📞 6281565490</a>
      <a href="mailto:sharivunnam1903@gmail.com">✉️ sharivunnam1903@gmail.com</a>
    </div>
  </div>
</section>

<footer>© 2026 Shari Punnisa</footer>

</body>
</html>
