
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Jayson J. Alejandre | IT Portfolio</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;scroll-behavior:smooth}
body{font-family:Arial,sans-serif;background:#0b1020;color:#f5f7ff;line-height:1.6}
nav{position:sticky;top:0;background:#0b1020ee;backdrop-filter:blur(12px);padding:18px 8%;display:flex;justify-content:space-between;align-items:center;z-index:10;border-bottom:1px solid #ffffff15}
.logo{font-weight:bold;color:#69a8ff;font-size:20px}
nav a{color:#ddd;text-decoration:none;margin-left:20px;font-size:14px}
nav a:hover{color:#69a8ff}
section{padding:85px 10%;scroll-margin-top:65px}
.hero{min-height:85vh;display:flex;align-items:center;justify-content:center;text-align:center;background:radial-gradient(circle at top,#20396c,#0b1020 65%)}
.hero-content{max-width:800px}
.tag{color:#78b5ff;letter-spacing:3px;font-size:13px;text-transform:uppercase}
h1{font-size:clamp(38px,7vw,68px);line-height:1.15;margin:20px 0}
h1 span{color:#69a8ff}
.hero p{color:#b8c2d8;font-size:18px;margin:15px auto 28px}
.btn{display:inline-block;padding:13px 24px;border-radius:8px;background:#397fe5;color:white;text-decoration:none;margin:6px;transition:.3s}
.btn:hover{transform:translateY(-4px);background:#5597ff}
.btn-outline{background:transparent;border:1px solid #69a8ff;color:#a9ceff}
h2{font-size:34px;margin-bottom:20px}
.subtitle{color:#aab5ca;margin-bottom:30px}
.about,.contact{text-align:center;max-width:850px;margin:auto}
.about p,.contact p{color:#bdc7d9;font-size:17px}
.skills,.projects{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px}
.card{background:#151e34;border:1px solid #ffffff14;border-radius:14px;padding:25px;transition:.3s}
.card:hover{transform:translateY(-7px);border-color:#5799f5}
.card h3{color:#8dbdff;margin-bottom:10px}
.card p{color:#b8c2d8;font-size:14px}
.project-link{display:inline-block;color:#83b8ff;text-decoration:none;margin-top:18px;font-weight:bold}
.project-link:hover{color:white}
footer{text-align:center;padding:25px;color:#8491a8;border-top:1px solid #ffffff15}
.reveal{opacity:0;transform:translateY(25px);transition:opacity .7s,transform .7s}
.reveal.show{opacity:1;transform:translateY(0)}
@media(max-width:650px){nav{padding:15px 5%;flex-wrap:wrap;gap:12px}nav a{margin:0 8px 0 0;font-size:12px}section{padding:65px 7%}.hero{min-height:75vh}}
</style>
</head>
<body>

<nav>
  <div class="logo">JJA. Portfolio</div>
  <div>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<section class="hero" id="home">
  <div class="hero-content reveal">
    <div class="tag">Personal IT Portfolio</div>
    <h1>Hi, I'm <span>Jayson J. Alejandre</span></h1>
    <p>An Information Technology student interested in web development, technology, and creating useful digital solutions.</p>
    <a class="btn" href="#projects">View My Projects</a>
    <a class="btn btn-outline" href="#contact">Contact Me</a>
  </div>
</section>

<section id="about" class="about reveal">
  <h2>About Me</h2>
  <p class="subtitle">Get to know me</p>
  <p>Hello! I am Jayson J. Alejandre, an Information Technology student who enjoys learning about computers, programming, and web development. I continue to improve my skills by working on projects and exploring new technologies.</p>
</section>

<section id="skills" class="reveal">
  <h2>My Skills</h2>
  <p class="subtitle">Technologies and areas I am learning</p>
  <div class="skills">
    <div class="card"><h3>HTML & CSS</h3><p>Creating and styling responsive web pages.</p></div>
    <div class="card"><h3>JavaScript</h3><p>Adding interactive features to websites.</p></div>
    <div class="card"><h3>Python</h3><p>Learning programming and application development.</p></div>
    <div class="card"><h3>Database</h3><p>Working with data and database concepts.</p></div>
  </div>
</section>

<section id="projects" class="reveal">
  <h2>My Projects</h2>
  <p class="subtitle">Some of my school and development projects</p>
  <div class="projects">
    <div class="card">
      <h3>School Lost and Found</h3>
      <p>A web-based system concept for reporting and managing lost and found items in school.</p>
      <a class="project-link" href="school-lost-found/index.html">View Live Demo →</a>
    </div>
    <div class="card">
      <h3>BlueStar Express</h3>
      <p>A bus service website concept featuring routes, schedules, and customer information.</p>
      <a class="project-link" href="bluestar-express/index.html">View Live Demo →</a>
    </div>
    <div class="card">
      <h3>Bank Queue System</h3>
      <p>A queue management system concept designed to organize customer queuing.</p>
      <a class="project-link" href="bank-queue/index.html">View Live Demo →</a>
    </div>
  </div>
</section>

<section id="contact" class="contact reveal">
  <h2>Contact Me</h2>
  <p class="subtitle">Let's connect</p>
  <p>Email: itsjaysalejandre@gmail.com</p>
  <a class="btn" href="mailto:itsjaysalejandre@gmail.com">Send Me an Email</a>
</section>

<footer>
  © <span id="year"></span> Jayson J. Alejandre | Personal IT Portfolio
</footer>

<script>
document.getElementById("year").textContent = new Date().getFullYear();
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if(entry.isIntersecting) entry.target.classList.add("show");
  });
},{threshold:0.12});
document.querySelectorAll(".reveal").forEach(el => observer.observe(el));
</script>
</body>
</html>
