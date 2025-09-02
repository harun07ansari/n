<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Harun Ansari · Portfolio</title>
  <meta name="description" content="Personal portfolio of Harun Ansari — projects, skills, experience, and contact." />
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH" crossorigin="anonymous">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.css">
  <style>
    :root {
      --bg: #0b1221;          /* Deep navy */
      --card: #111a33;        /* Card surface */
      --acc: #7c5cff;         /* Accent */
      --text: #e6e8ef;        /* Primary text */
      --muted: #9aa3b2;       /* Muted text */
    }
    html { scroll-behavior: smooth; }
    body { background: radial-gradient(1200px 800px at 80% -20%, #1a2240 0%, #0b1221 60%), var(--bg); color: var(--text); }
    .navbar { backdrop-filter: blur(8px); background: rgba(11,18,33,.7)!important; }
    .nav-link { color: var(--muted)!important; }
    .nav-link.active, .nav-link:hover { color: var(--text)!important; }
    .btn-accent { background: var(--acc); color: #0b1221; border: 0; }
    .btn-accent:hover { filter: brightness(1.1); }
    .badge-skill { background: rgba(124,92,255,.15); color: #cfc7ff; border: 1px solid rgba(124,92,255,.35); }
    .card { background: linear-gradient(180deg, rgba(255,255,255,.02), rgba(255,255,255,.00)); border: 1px solid rgba(255,255,255,.08); }
    .section { padding: 4.5rem 0; }
    .hero-title { font-size: clamp(2rem, 4vw + 1rem, 3.2rem); }
    .hero-sub { color: var(--muted); max-width: 60ch; }
    .avatar { width: 88px; height: 88px; border-radius: 50%; object-fit: cover; border: 3px solid rgba(124,92,255,.5); }
    .link-muted { color: var(--muted); }
    .link-muted:hover { color: var(--text); }
    .shadow-soft { box-shadow: 0 10px 30px rgba(0,0,0,.2); }
    .divider { height: 1px; background: linear-gradient(90deg, rgba(124,92,255,0) 0%, rgba(124,92,255,.4) 50%, rgba(124,92,255,0) 100%); opacity:.6; }
    .project-img { aspect-ratio: 16/9; object-fit: cover; border-radius: .8rem; border:1px solid rgba(255,255,255,.08); }
    .timeline::before { content: ""; position: absolute; left: 12px; top: 0; bottom: 0; width: 2px; background: rgba(255,255,255,.12); }
    .timeline-item { position: relative; padding-left: 2.5rem; }
    .timeline-item::before { content: ""; position: absolute; left: 6px; top: .35rem; width: 14px; height: 14px; border-radius: 50%; background: var(--acc); box-shadow: 0 0 0 3px rgba(124,92,255,.2); }
    footer { border-top: 1px solid rgba(255,255,255,.08); }
    .glass { background: rgba(255,255,255,.03); border: 1px solid rgba(255,255,255,.08); backdrop-filter: blur(6px); }
    .cta { background: linear-gradient(135deg, rgba(124,92,255,.18), rgba(124,92,255,.04)); }
    .form-control, .form-select { background: #0f1830; border: 1px solid rgba(255,255,255,.12); color: var(--text); }
    .form-control:focus { border-color: var(--acc); box-shadow: 0 0 0 .2rem rgba(124,92,255,.25); }
    .btn-outline-light { border-color: rgba(255,255,255,.25); }
  </style>
</head>
<body>
  <!-- Navbar -->
  <nav class="navbar navbar-expand-lg sticky-top">
    <div class="container">
      <a class="navbar-brand text-white fw-semibold" href="#home"><i class="bi bi-code-square me-2"></i>Harun</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#nav" aria-controls="nav" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="nav">
        <ul class="navbar-nav ms-auto mb-2 mb-lg-0">
          <li class="nav-item"><a class="nav-link active" href="#home">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="#projects">Projects</a></li>
          <li class="nav-item"><a class="nav-link" href="#skills">Skills</a></li>
          <li class="nav-item"><a class="nav-link" href="#experience">Experience</a></li>
          <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- Hero -->
  <header id="home" class="section">
    <div class="container">
      <div class="row align-items-center g-4">
        <div class="col-lg-7">
          <div class="d-flex align-items-center gap-3 mb-3">
            <img class="avatar" src="https://images.unsplash.com/photo-1502685104226-ee32379fefbe?q=80&w=200&auto=format&fit=crop" alt="Profile" />
            <div>
              <span class="badge rounded-pill badge-skill">ECE @ KGEC</span>
              <span class="badge rounded-pill badge-skill ms-2">MERN • DSP</span>
            </div>
          </div>
          <h1 class="hero-title fw-bold">Hi, I'm Harun — building thoughtful web apps & DSP projects.</h1>
          <p class="hero-sub">Electronics & Communication undergrad (2023–27). I enjoy shipping full‑stack features, optimizing algorithms, and exploring speech signal processing.</p>
          <div class="d-flex gap-2">
            <a href="#projects" class="btn btn-accent btn-lg shadow-soft"><i class="bi bi-rocket-takeoff me-2"></i>See Projects</a>
            <a href="https://github.com" target="_blank" class="btn btn-outline-light btn-lg"><i class="bi bi-github me-2"></i>GitHub</a>
            <a href="#contact" class="btn btn-outline-light btn-lg"><i class="bi bi-envelope me-2"></i>Contact</a>
          </div>
        </div>
        <div class="col-lg-5">
          <div class="card glass p-4 shadow-soft">
            <h5 class="mb-3">Quick Facts</h5>
            <ul class="list-unstyled mb-0">
              <li class="mb-2"><i class="bi bi-geo-alt me-2"></i>Kalyani, WB, India</li>
              <li class="mb-2"><i class="bi bi-mortarboard me-2"></i>B.Tech (ECE), 2027</li>
              <li class="mb-2"><i class="bi bi-award me-2"></i>DSP Project: Vowel vs Consonant Analysis</li>
              <li class="mb-2"><i class="bi bi-briefcase me-2"></i>Internship: MERN Task Manager App</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </header>

  <div class="divider container rounded-5"></div>

  <!-- Projects -->
  <section id="projects" class="section">
    <div class="container">
      <div class="d-flex align-items-center justify-content-between mb-3">
        <h2 class="fw-bold">Featured Projects</h2>
        <a class="link-muted" href="https://github.com" target="_blank"><i class="bi bi-box-arrow-up-right me-1"></i>All repos</a>
      </div>
      <div class="row g-4">
        <!-- Project 1 -->
        <div class="col-md-6 col-lg-4">
          <div class="card h-100 p-3">
            <img class="project-img mb-3" src="https://images.unsplash.com/photo-1527430253228-e93688616381?q=80&w=800&auto=format&fit=crop" alt="Task Manager App" />
            <h5 class="mb-1">MERN Task Manager</h5>
            <p class="text-secondary mb-2">Auth, CRUD, filters, and deployment. Clean UI & REST API.</p>
            <div class="mb-3 d-flex flex-wrap gap-2">
              <span class="badge rounded-pill badge-skill">MongoDB</span>
              <span class="badge rounded-pill badge-skill">Express</span>
              <span class="badge rounded-pill badge-skill">React</span>
              <span class="badge rounded-pill badge-skill">Node</span>
            </div>
            <div class="d-flex gap-2 mt-auto">
              <a class="btn btn-outline-light btn-sm" href="#" target="_blank"><i class="bi bi-globe me-1"></i>Live</a>
              <a class="btn btn-accent btn-sm" href="#" target="_blank"><i class="bi bi-github me-1"></i>Code</a>
            </div>
          </div>
        </div>
        <!-- Project 2 -->
        <div class="col-md-6 col-lg-4">
          <div class="card h-100 p-3">
            <img class="project-img mb-3" src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=800&auto=format&fit=crop" alt="iLovePDF-like App" />
            <h5 class="mb-1">PDF Utility Web App</h5>
            <p class="text-secondary mb-2">Merge, split, compress PDFs with queue & status feedback.</p>
            <div class="mb-3 d-flex flex-wrap gap-2">
              <span class="badge rounded-pill badge-skill">Next.js</span>
              <span class="badge rounded-pill badge-skill">Worker</span>
              <span class="badge rounded-pill badge-skill">FFmpeg/WASM</span>
            </div>
            <div class="d-flex gap-2 mt-auto">
              <a class="btn btn-outline-light btn-sm" href="#" target="_blank"><i class="bi bi-globe me-1"></i>Live</a>
              <a class="btn btn-accent btn-sm" href="#" target="_blank"><i class="bi bi-github me-1"></i>Code</a>
            </div>
          </div>
        </div>
        <!-- Project 3 -->
        <div class="col-md-6 col-lg-4">
          <div class="card h-100 p-3">
            <img class="project-img mb-3" src="https://images.unsplash.com/photo-1518779578993-ec3579fee39f?q=80&w=800&auto=format&fit=crop" alt="DSP Speech Analysis" />
            <h5 class="mb-1">Speech DSP Analysis</h5>
            <p class="text-secondary mb-2">Spectral & temporal analysis of vowels vs consonants.</p>
            <div class="mb-3 d-flex flex-wrap gap-2">
              <span class="badge rounded-pill badge-skill">Python</span>
              <span class="badge rounded-pill badge-skill">NumPy</span>
              <span class="badge rounded-pill badge-skill">Matplotlib</span>
            </div>
            <div class="d-flex gap-2 mt-auto">
              <a class="btn btn-outline-light btn-sm" href="#" target="_blank"><i class="bi bi-file-earmark-text me-1"></i>Report</a>
              <a class="btn btn-accent btn-sm" href="#" target="_blank"><i class="bi bi-github me-1"></i>Code</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Skills -->
  <section id="skills" class="section">
    <div class="container">
      <h2 class="fw-bold mb-4">Skills</h2>
      <div class="row g-3">
        <div class="col-md-6 col-lg-3">
          <div class="card p-3 h-100">
            <div class="d-flex align-items-center gap-2 mb-2"><i class="bi bi-braces fs-4"></i><h6 class="mb-0">Languages</h6></div>
            <p class="text-secondary mb-2">C, C++, JavaScript, Python</p>
            <div class="d-flex flex-wrap gap-2">
              <span class="badge rounded-pill badge-skill">C</span>
              <span class="badge rounded-pill badge-skill">C++</span>
              <span class="badge rounded-pill badge-skill">JS</span>
              <span class="badge rounded-pill badge-skill">Python</span>
            </div>
          </div>
        </div>
        <div class="col-md-6 col-lg-3">
          <div class="card p-3 h-100">
            <div class="d-flex align-items-center gap-2 mb-2"><i class="bi bi-window fs-4"></i><h6 class="mb-0">Frontend</h6></div>
            <p class="text-secondary mb-2">HTML, CSS, Bootstrap, React</p>
            <div class="d-flex flex-wrap gap-2">
              <span class="badge rounded-pill badge-skill">Bootstrap</span>
              <span class="badge rounded-pill badge-skill">React</span>
              <span class="badge rounded-pill badge-skill">Vite</span>
            </div>
          </div>
        </div>
        <div class="col-md-6 col-lg-3">
          <div class="card p-3 h-100">
            <div class="d-flex align-items-center gap-2 mb-2"><i class="bi bi-hdd-network fs-4"></i><h6 class="mb-0">Backend</h6></div>
            <p class="text-secondary mb-2">Node, Express, REST APIs</p>
            <div class="d-flex flex-wrap gap-2">
              <span class="badge rounded-pill badge-skill">Node</span>
              <span class="badge rounded-pill badge-skill">Express</span>
              <span class="badge rounded-pill badge-skill">MongoDB</span>
            </div>
          </div>
        </div>
        <div class="col-md-6 col-lg-3">
          <div class="card p-3 h-100">
            <div class="d-flex align-items-center gap-2 mb-2"><i class="bi bi-soundwave fs-4"></i><h6 class="mb-0">DSP</h6></div>
            <p class="text-secondary mb-2">Signal processing, plots, analysis</p>
            <div class="d-flex flex-wrap gap-2">
              <span class="badge rounded-pill badge-skill">NumPy</span>
              <span class="badge rounded-pill badge-skill">Matplotlib</span>
              <span class="badge rounded-pill badge-skill">SciPy</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Experience / Timeline -->
  <section id="experience" class="section">
    <div class="container">
      <h2 class="fw-bold mb-4">Experience</h2>
      <div class="position-relative timeline ps-3">
        <div class="timeline-item mb-4">
          <h6 class="mb-1">Intern — MERN Task Manager</h6>
          <div class="text-secondary small">Summer 2025 · Remote</div>
          <p class="mb-0 mt-2">Implemented auth, CRUD flows, and filtering; deployed full-stack app; improved performance by 25% using memoization and pagination.</p>
        </div>
        <div class="timeline-item mb-4">
          <h6 class="mb-1">DSP Project — Speech Analysis</h6>
          <div class="text-secondary small">2024–2025 · KGEC</div>
          <p class="mb-0 mt-2">Compared vowels vs consonants using spectral & temporal features; authored report and visualization dashboards.</p>
        </div>
        <div class="timeline-item">
          <h6 class="mb-1">Open Source</h6>
          <div class="text-secondary small">Ongoing</div>
          <p class="mb-0 mt-2">Contributions to utility libraries and student tools; code reviews and issue triage.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA -->
  <section class="section cta">
    <div class="container">
      <div class="row align-items-center g-4">
        <div class="col-lg-8">
          <h3 class="fw-bold mb-1">Open to internships & freelance work</h3>
          <p class="text-secondary mb-0">Have a project in mind? Let's build something users love.</p>
        </div>
        <div class="col-lg-4 text-lg-end">
          <a href="#contact" class="btn btn-accent btn-lg"><i class="bi bi-chat-dots me-2"></i>Start a conversation</a>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="section">
    <div class="container">
      <h2 class="fw-bold mb-4">Contact</h2>
      <div class="row g-4">
        <div class="col-lg-7">
          <form class="needs-validation" novalidate action="https://formspree.io/f/your-id" method="POST">
            <div class="row g-3">
              <div class="col-md-6">
                <label class="form-label">Name</label>
                <input type="text" class="form-control" name="name" required>
                <div class="invalid-feedback">Please enter your name.</div>
              </div>
              <div class="col-md-6">
                <label class="form-label">Email</label>
                <input type="email" class="form-control" name="email" required>
                <div class="invalid-feedback">Please enter a valid email.</div>
              </div>
              <div class="col-12">
                <label class="form-label">Message</label>
                <textarea class="form-control" name="message" rows="5" required></textarea>
                <div class="invalid-feedback">Please write a message.</div>
              </div>
              <div class="col-12 d-flex gap-2">
                <button class="btn btn-accent" type="submit"><i class="bi bi-send me-2"></i>Send</button>
                <a class="btn btn-outline-light" href="mailto:you@example.com"><i class="bi bi-envelope-open me-2"></i>Email me</a>
              </div>
            </div>
          </form>
        </div>
        <div class="col-lg-5">
          <div class="card p-3 h-100">
            <h6 class="mb-3">Links</h6>
            <ul class="list-unstyled">
              <li class="mb-2"><i class="bi bi-github me-2"></i><a class="link-muted" target="_blank" href="https://github.com/">github.com/yourname</a></li>
              <li class="mb-2"><i class="bi bi-linkedin me-2"></i><a class="link-muted" target="_blank" href="https://linkedin.com/in/">linkedin.com/in/yourname</a></li>
              <li class="mb-2"><i class="bi bi-globe me-2"></i><a class="link-muted" target="_blank" href="#">yourdomain.dev</a></li>
            </ul>
            <h6 class="mt-3 mb-2">Location</h6>
            <p class="text-secondary mb-0">Kalyani, West Bengal · IST (UTC+05:30)</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <footer class="py-4">
    <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center gap-3">
      <div class="text-secondary">© <span id="year"></span> Harun Ansari. All rights reserved.</div>
      <div class="d-flex gap-3">
        <a class="link-muted" href="#home"><i class="bi bi-arrow-up"></i> Back to top</a>
      </div>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-YvpcrYf0tY3lHB60NNkmXc5s9fDVZLESaAA55NDzOxhy9GkcIdslK1eN7N6jIeHz" crossorigin="anonymous"></script>
  <script>
    // Active nav link on scroll
    const sections = document.querySelectorAll('section, header');
    const navLinks = document.querySelectorAll('.nav-link');
    const setActive = () => {
      let current = 'home';
      sections.forEach(sec => {
        const top = window.scrollY;
        const offset = sec.offsetTop - 120;
        const height = sec.offsetHeight;
        if (top >= offset && top < offset + height) current = sec.id || 'home';
      });
      navLinks.forEach(l => l.classList.toggle('active', l.getAttribute('href') === '#' + current));
    };
    window.addEventListener('scroll', setActive); setActive();

    // Bootstrap validation
    (() => {
      const forms = document.querySelectorAll('.needs-validation');
      Array.from(forms).forEach(form => {
        form.addEventListener('submit', event => {
          if (!form.checkValidity()) { event.preventDefault(); event.stopPropagation(); }
          form.classList.add('was-validated');
        }, false);
      });
    })();

    // Current year
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
