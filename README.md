# techxp-portfolio
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Johani Tamano | CloudXP // TechXP Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&family=JetBrains+Mono:wght@500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      /* Dark Midnight & Sapphire Blue Editorial Palette */
      --bg-base: #0b111e;
      --bg-surface: #111a2e;
      --bg-card: #16223b;
      --bg-card-inner: #10192c;
      --border-subtle: rgba(147, 197, 253, 0.16);
      --border-accent: rgba(96, 165, 250, 0.42);

      --blue-accent: #60a5fa;
      --blue-bright: #93c5fd;
      --blue-btn: #3b82f6;
      --blue-btn-hover: #2563eb;
      --sky-pill: rgba(59, 130, 246, 0.16);

      --text-primary: #f1f5f9;
      --text-secondary: #cbd5e1;
      --text-muted: #94a3b8;

      --font-serif: 'Cormorant Garamond', Georgia, serif;
      --font-sans: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
      --font-mono: 'JetBrains Mono', monospace;

      --radius-xl: 20px;
      --radius-lg: 14px;
      --radius-md: 10px;
      --transition: all 0.25s ease;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: var(--font-sans);
      background-color: var(--bg-base);
      color: var(--text-primary);
      line-height: 1.65;
      min-height: 100vh;
      background-image:
        radial-gradient(circle at 15% 10%, rgba(37, 99, 235, 0.16) 0%, transparent 40%),
        radial-gradient(circle at 85% 40%, rgba(14, 165, 233, 0.1) 0%, transparent 45%),
        radial-gradient(circle at 50% 90%, rgba(29, 78, 216, 0.14) 0%, transparent 50%);
      background-attachment: fixed;
    }

    /* Sticky Top Navigation */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 60;
      background: rgba(11, 17, 30, 0.88);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border-subtle);
      padding: 12px 18px;
    }

    .topbar-inner {
      max-width: 960px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .brand-row {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-badge {
      width: 36px;
      height: 36px;
      border-radius: 9px;
      background: var(--bg-card);
      border: 1px solid var(--border-accent);
      color: var(--blue-bright);
      font-family: var(--font-mono);
      font-weight: 600;
      font-size: 0.85rem;
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }

    .brand-meta {
      display: flex;
      flex-direction: column;
    }

    .brand-kicker {
      font-family: var(--font-mono);
      font-size: 0.66rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--blue-accent);
    }

    .brand-name {
      font-size: 0.92rem;
      font-weight: 700;
      color: var(--text-primary);
    }

    .nav-row {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
    }

    .nav-row a {
      text-decoration: none;
      color: var(--text-secondary);
      font-size: 0.78rem;
      font-weight: 600;
      transition: var(--transition);
    }

    .nav-row a:hover {
      color: var(--blue-bright);
    }

    /* Main Container */
    .container {
      max-width: 960px;
      margin: 0 auto;
      padding: 24px 16px 64px;
      display: flex;
      flex-direction: column;
      gap: 28px;
    }

    /* Main Panel Cards */
    .panel-card {
      background: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-xl);
      padding: 26px 22px;
      box-shadow: 0 18px 40px -15px rgba(0, 0, 0, 0.55);
    }

    .kicker-label {
      display: block;
      font-family: var(--font-mono);
      font-size: 0.7rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--blue-accent);
      margin-bottom: 8px;
    }

    .serif-title {
      font-family: var(--font-serif);
      font-size: clamp(1.85rem, 4.5vw, 2.5rem);
      font-weight: 700;
      line-height: 1.12;
      color: var(--text-primary);
      margin-bottom: 12px;
    }

    .section-lead {
      font-size: 0.92rem;
      color: var(--text-secondary);
      margin-bottom: 20px;
    }

    /* Hero Section */
    .hero-photo-wrap {
      display: flex;
      flex-direction: column;
      align-items: center;
      margin-bottom: 20px;
      gap: 8px;
    }

    .hero-photo-box {
      position: relative;
      width: 118px;
      height: 118px;
      border-radius: 18px;
      padding: 3px;
      background: linear-gradient(135deg, var(--blue-btn), var(--blue-bright));
      box-shadow: 0 10px 25px rgba(37, 99, 235, 0.3);
    }

    .hero-photo {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 15px;
      display: block;
      background: var(--bg-card);
    }

    .photo-upload-trigger {
      position: absolute;
      bottom: -8px;
      right: -10px;
      background: var(--blue-btn);
      color: #ffffff;
      border: 2px solid var(--bg-surface);
      border-radius: 999px;
      padding: 4px 10px;
      font-size: 0.68rem;
      font-weight: 700;
      cursor: pointer;
      transition: var(--transition);
    }

    .photo-upload-trigger:hover {
      background: var(--blue-btn-hover);
    }

    .reset-photo-btn {
      background: none;
      border: none;
      color: var(--blue-accent);
      font-size: 0.72rem;
      text-decoration: underline;
      cursor: pointer;
      display: none;
    }

    .school-pill-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      border: 1px solid var(--border-subtle);
      background: var(--bg-card-inner);
      border-radius: 999px;
      padding: 8px 16px;
      margin-bottom: 18px;
      font-family: var(--font-mono);
      font-size: 0.66rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--blue-bright);
    }

    .hero-bio {
      font-size: 0.94rem;
      color: var(--text-secondary);
      margin-bottom: 18px;
    }

    .hero-bio strong {
      color: var(--text-primary);
    }

    .focus-pills {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 18px;
    }

    .focus-pill {
      border: 1px solid var(--border-subtle);
      background: var(--bg-card-inner);
      border-radius: 10px;
      padding: 9px 14px;
      font-size: 0.82rem;
      color: var(--text-secondary);
    }

    .focus-pill strong {
      color: var(--blue-bright);
    }

    .meta-footer-box {
      border-top: 1px solid var(--border-subtle);
      padding-top: 14px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      font-family: var(--font-mono);
      font-size: 0.74rem;
      color: var(--text-muted);
    }

    .meta-footer-box strong {
      color: var(--blue-bright);
    }

    .archive-tag {
      display: inline-block;
      margin-top: 6px;
      width: fit-content;
      border: 1px solid var(--border-accent);
      background: var(--sky-pill);
      color: var(--blue-bright);
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.7rem;
    }

    /* Sub-cards Stack (Objectives, Skills, Web Apps) */
    .stack-list {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .sub-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 20px 18px;
      transition: var(--transition);
    }

    .sub-card:hover {
      border-color: var(--border-accent);
    }

    .sub-card-kicker {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      font-family: var(--font-mono);
      font-size: 0.68rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--blue-accent);
      margin-bottom: 8px;
    }

    .pill-tag {
      border: 1px solid var(--border-subtle);
      background: var(--bg-card-inner);
      color: var(--blue-bright);
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 0.64rem;
    }

    .sub-card-title {
      font-family: var(--font-serif);
      font-size: 1.45rem;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 8px;
      line-height: 1.2;
    }

    .sub-card p {
      font-size: 0.89rem;
      color: var(--text-secondary);
    }

    /* Dual Inner Boxes for Everyday Habits / Skills */
    .dual-habit-boxes {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-top: 12px;
    }

    .habit-inner {
      background: var(--bg-card-inner);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 12px 14px;
    }

    .habit-inner-label {
      display: block;
      font-family: var(--font-mono);
      font-size: 0.65rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--blue-accent);
      margin-bottom: 4px;
    }

    .habit-inner p {
      font-size: 0.84rem;
      color: var(--text-secondary);
    }

    /* Web Apps Buttons */
    .tech-badges {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }

    .app-actions {
      display: flex;
      gap: 10px;
      margin-top: 16px;
      flex-wrap: wrap;
    }

    .btn-blue {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      background: var(--blue-btn);
      color: #ffffff;
      text-decoration: none;
      font-size: 0.82rem;
      font-weight: 700;
      padding: 9px 16px;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      transition: var(--transition);
    }

    .btn-blue:hover {
      background: var(--blue-btn-hover);
      transform: translateY(-1px);
    }

    .btn-outline {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      background: var(--bg-card-inner);
      color: var(--text-primary);
      text-decoration: none;
      font-size: 0.82rem;
      font-weight: 600;
      padding: 9px 16px;
      border-radius: 999px;
      border: 1px solid var(--border-subtle);
      cursor: pointer;
      transition: var(--transition);
    }

    .btn-outline:hover {
      border-color: var(--blue-accent);
      color: var(--blue-bright);
    }

    /* Weeks 1-18 Grid */
    .week-filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 16px;
    }

    .filter-chip {
      background: var(--bg-card-inner);
      color: var(--text-secondary);
      border: 1px solid var(--border-subtle);
      border-radius: 999px;
      padding: 6px 13px;
      font-size: 0.76rem;
      font-weight: 600;
      cursor: pointer;
      transition: var(--transition);
    }

    .filter-chip.active,
    .filter-chip:hover {
      background: var(--blue-btn);
      color: #ffffff;
      border-color: var(--blue-btn);
    }

    .weeks-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(215px, 1fr));
      gap: 12px;
    }

    .week-item {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 14px;
      cursor: pointer;
      transition: var(--transition);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .week-item:hover {
      border-color: var(--blue-accent);
      transform: translateY(-2px);
    }

    .week-item-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-family: var(--font-mono);
      font-size: 0.7rem;
      color: var(--blue-accent);
      margin-bottom: 6px;
    }

    .week-item h4 {
      font-size: 0.9rem;
      color: var(--text-primary);
      font-weight: 600;
      margin-bottom: 4px;
    }

    .week-item span {
      font-size: 0.74rem;
      color: var(--text-muted);
    }

    /* Contact / Social Links */
    .contact-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 10px;
    }

    .contact-card {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 12px 15px;
      text-decoration: none;
      color: var(--text-primary);
      font-size: 0.86rem;
      font-weight: 600;
      cursor: pointer;
      transition: var(--transition);
    }

    .contact-card:hover {
      border-color: var(--blue-accent);
      background: var(--bg-card-inner);
    }

    .contact-card small {
      font-family: var(--font-mono);
      font-size: 0.72rem;
      color: var(--blue-accent);
    }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(5, 9, 18, 0.78);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-panel {
      background: var(--bg-surface);
      border: 1px solid var(--border-accent);
      border-radius: var(--radius-xl);
      max-width: 500px;
      width: 100%;
      padding: 24px;
    }

    .modal-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
      margin-bottom: 12px;
    }

    .modal-close {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
      width: 32px;
      height: 32px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 1.1rem;
    }

    .modal-list {
      margin: 14px 0 18px 18px;
      font-size: 0.88rem;
      color: var(--text-secondary);
    }

    .modal-list li {
      margin-bottom: 6px;
    }

    /* Toast */
    .toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: var(--blue-btn);
      color: #ffffff;
      padding: 10px 16px;
      border-radius: 10px;
      font-size: 0.82rem;
      font-weight: 600;
      opacity: 0;
      transform: translateY(10px);
      pointer-events: none;
      transition: var(--transition);
      z-index: 120;
    }

    .toast.show {
      opacity: 1;
      transform: translateY(0);
    }

    footer {
      text-align: center;
      font-family: var(--font-mono);
      font-size: 0.75rem;
      color: var(--text-muted);
      padding-bottom: 24px;
    }

    @media (min-width: 768px) {
      .topbar-inner {
        flex-direction: row;
        align-items: center;
        justify-content: space-between;
      }

      .panel-card {
        padding: 32px 30px;
      }

      .dual-habit-boxes {
        display: grid;
        grid-template-columns: 1fr 1fr;
      }
    }
  </style>
</head>
<body>
  <!-- Sticky Top Navigation -->
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand-row">
        <div class="brand-badge">JT</div>
        <div class="brand-meta">
          <span class="brand-kicker">CLOUDXP // TECHXP</span>
          <span class="brand-name">Johani Umpong Tamano</span>
        </div>
      </div>
      <nav class="nav-row" aria-label="Main Navigation">
        <a href="#about">About &amp; Objectives</a>
        <a href="#skills">Skills</a>
        <a href="#webapps">5 Web Apps</a>
        <a href="#weeks">Weeks 1–18</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <!-- 1. Hero Card -->
    <section id="about" class="panel-card">
      <div class="hero-photo-wrap">
        <div class="hero-photo-box">
          <img
            id="profilePreview"
            src="profile.jpg"
            alt="Johani Umpong Tamano"
            class="hero-photo"
            onerror="handlePhotoFallback(this)"
          />
          <input type="file" id="photoInput" accept="image/*" style="display: none;" onchange="previewPhoto(event)" />
          <button type="button" class="photo-upload-trigger" onclick="document.getElementById('photoInput').click()">
            + Photo
          </button>
        </div>
        <button type="button" id="resetPhotoBtn" class="reset-photo-btn" onclick="resetPhoto()">
          Reset photo preview
        </button>
      </div>

      <div class="school-pill-bar">
        <span>BS INFORMATION TECHNOLOGY</span>
        <span>&bull;</span>
        <span>COTABATO STATE UNIVERSITY</span>
      </div>

      <h1 class="serif-title">Johani Umpong Tamano</h1>

      <p class="hero-bio">
        Undergraduate Information Technology student at <strong>Cotabato State University</strong> in <strong>Cotabato City</strong>. Focused on building practical web applications with HTML, CSS, JavaScript, PHP, and MySQL, structuring clean databases through normalization and Entity-Relationship Diagrams (ERDs), and practicing network topology and troubleshooting in Cisco Packet Tracer.
      </p>

      <div class="focus-pills">
        <div class="focus-pill"><strong>Web Apps:</strong> HTML + CSS + JS + PHP + MySQL</div>
        <div class="focus-pill"><strong>Database Design:</strong> Normalization &amp; ERDs</div>
        <div class="focus-pill"><strong>Networking:</strong> Cisco Packet Tracer</div>
      </div>

      <div class="meta-footer-box">
        <div><strong>PROGRAM:</strong> BSIT Undergraduate</div>
        <div><strong>BASE:</strong> Cotabato City, PH</div>
        <span class="archive-tag">CloudXP // TechXP Archive</span>
      </div>
    </section>

    <!-- 2. Direction & Purpose (3-Tier Objectives) -->
    <section id="objectives" class="panel-card">
      <span class="kicker-label">DIRECTION &amp; PURPOSE</span>
      <h2 class="serif-title">Academic, Technical &amp; Career Objectives</h2>
      <p class="section-lead">
        Clear goals guiding coursework across all 18 weeks, five required web applications, database architecture, and network labs.
      </p>

      <div class="stack-list">
        <article class="sub-card">
          <div class="sub-card-kicker"><span>01 // ACADEMIC</span></div>
          <h3 class="sub-card-title">Academic Objective</h3>
          <p>
            Complete BSIT coursework at Cotabato State University with strong documentation across all 18 weeks, mastering database normalization, ERD modeling, web application workflows, and network simulation in Cisco Packet Tracer.
          </p>
        </article>

        <article class="sub-card">
          <div class="sub-card-kicker"><span>02 // TECHNICAL</span></div>
          <h3 class="sub-card-title">Technical Objective</h3>
          <p>
            Build clean, responsive, and dependable web applications using HTML, CSS, JavaScript, PHP, and MySQL while applying methodical debugging, structured file organization, and safe digital and network security practices.
          </p>
        </article>

        <article class="sub-card">
          <div class="sub-card-kicker"><span>03 // CAREER</span></div>
          <h3 class="sub-card-title">Career Objective</h3>
          <p>
            Grow into a reliable junior web developer, database-oriented builder, or IT support practitioner who creates clear user-friendly systems and communicates technical solutions calmly and effectively.
          </p>
        </article>
      </div>
    </section>

    <!-- 3. Core Skills & Hidden Everyday Strengths -->
    <section id="skills" class="panel-card">
      <span class="kicker-label">CAPABILITIES &amp; EVERYDAY STRENGTHS</span>
      <h2 class="serif-title">Core Skills &amp; Hidden Everyday Skills</h2>
      <p class="section-lead">
        Technical competencies paired with practical everyday habits that translate directly into cleaner systems and smoother teamwork.
      </p>

      <div class="stack-list">
        <article class="sub-card">
          <div class="sub-card-kicker">
            <span>01</span>
            <span class="pill-tag">CORE SKILL</span>
          </div>
          <h3 class="sub-card-title">Problem Solving</h3>
          <div class="dual-habit-boxes">
            <div class="habit-inner">
              <span class="habit-inner-label">IN DAILY LIFE</span>
              <p>Breaking overwhelming tasks into small, manageable steps instead of guessing or panicking when something goes wrong.</p>
            </div>
            <div class="habit-inner">
              <span class="habit-inner-label">IN TECH &amp; PROJECTS</span>
              <p>Isolating PHP/PDO bugs, SQL query issues, and responsive CSS layout glitches systematically until resolved.</p>
            </div>
          </div>
        </article>

        <article class="sub-card">
          <div class="sub-card-kicker">
            <span>02</span>
            <span class="pill-tag">CORE SKILL</span>
          </div>
          <h3 class="sub-card-title">Information Management &amp; Organization</h3>
          <div class="dual-habit-boxes">
            <div class="habit-inner">
              <span class="habit-inner-label">IN DAILY LIFE</span>
              <p>Keeping schedules, notes, files, and records grouped logically so important details are easy to find anytime.</p>
            </div>
            <div class="habit-inner">
              <span class="habit-inner-label">IN TECH &amp; PROJECTS</span>
              <p>Designing normalized MySQL schemas (1NF–3NF), clean folder structures, and well-documented project repositories.</p>
            </div>
          </div>
        </article>

        <article class="sub-card">
          <div class="sub-card-kicker">
            <span>03</span>
            <span class="pill-tag">CORE SKILL</span>
          </div>
          <h3 class="sub-card-title">Basic Troubleshooting &amp; Security</h3>
          <div class="dual-habit-boxes">
            <div class="habit-inner">
              <span class="habit-inner-label">IN DAILY LIFE</span>
              <p>Double-checking permissions, verifying links before clicking, and testing backup plans before relying on a setup.</p>
            </div>
            <div class="habit-inner">
              <span class="habit-inner-label">IN TECH &amp; PROJECTS</span>
              <p>Verifying HTTPS redirects, protecting config files, testing mobile data vs. Wi-Fi performance, and checking VLAN connectivity.</p>
            </div>
          </div>
        </article>

        <article class="sub-card">
          <div class="sub-card-kicker">
            <span>04</span>
            <span class="pill-tag">EVERYDAY HABIT</span>
          </div>
          <h3 class="sub-card-title">Adaptability Under Pressure</h3>
          <div class="dual-habit-boxes">
            <div class="habit-inner">
              <span class="habit-inner-label">IN DAILY LIFE</span>
              <p>Adjusting calmly when schedules shift, files are misplaced, or requirements change close to a deadline.</p>
            </div>
            <div class="habit-inner">
              <span class="habit-inner-label">IN TECH &amp; PROJECTS</span>
              <p>Keeps coursework and web builds moving forward during revisions, live demos, and unexpected technical glitches.</p>
            </div>
          </div>
        </article>

        <article class="sub-card">
          <div class="sub-card-kicker">
            <span>05</span>
            <span class="pill-tag">EVERYDAY HABIT</span>
          </div>
          <h3 class="sub-card-title">Attention to Detail &amp; Consistency</h3>
          <div class="dual-habit-boxes">
            <div class="habit-inner">
              <span class="habit-inner-label">IN DAILY LIFE</span>
              <p>Catching small typos, mismatched labels, or out-of-place items before sharing work with others.</p>
            </div>
            <div class="habit-inner">
              <span class="habit-inner-label">IN TECH &amp; PROJECTS</span>
              <p>Prevents broken links, SQL column typos, and messy mobile tables—making systems look genuinely finished.</p>
            </div>
          </div>
        </article>

        <article class="sub-card">
          <div class="sub-card-kicker">
            <span>06</span>
            <span class="pill-tag">EVERYDAY HABIT</span>
          </div>
          <h3 class="sub-card-title">Empathy &amp; User Awareness</h3>
          <div class="dual-habit-boxes">
            <div class="habit-inner">
              <span class="habit-inner-label">IN DAILY LIFE</span>
              <p>Thinking about how another person feels or what might confuse them before they say anything.</p>
            </div>
            <div class="habit-inner">
              <span class="habit-inner-label">IN TECH &amp; PROJECTS</span>
              <p>Guides readable typography, intuitive navigation, helpful error messages, and comfortable mobile experiences.</p>
            </div>
          </div>
        </article>
      </div>
    </section>

    <!-- 4. 5 Required Web Applications -->
    <section id="webapps" class="panel-card">
      <span class="kicker-label">COURSEWORK DELIVERABLES</span>
      <h2 class="serif-title">5 Required Web Applications</h2>
      <p class="section-lead">
        Five required web applications—Plant Nursery, Volunteer Assignment, Club Member, Parking Permit, and Travel Package information systems—ready for your live links and repository URLs.
      </p>

      <div class="stack-list" id="appsList"></div>
    </section>

    <!-- 5. Weeks 1-18 Activities -->
    <section id="weeks" class="panel-card">
      <span class="kicker-label">WEB SYSTEMS &amp; TECHNOLOGIES SYLLABUS</span>
      <h2 class="serif-title">Weeks 1–18 Coursework &amp; Activities</h2>
      <p class="section-lead">
        18-week progression covering Foundations, Markup &amp; Styling, Client-Side Scripting, Server-Side Programming, Database Integration, Web Servers &amp; APIs, Media &amp; Modern Practices, Web Security, and Workflow &amp; Deployment.
      </p>

      <div class="week-filter-bar">
        <button type="button" class="filter-chip active" onclick="filterWeeks('all', this)">All Weeks (1–18)</button>
        <button type="button" class="filter-chip" onclick="filterWeeks('p1', this)">Weeks 1–6</button>
        <button type="button" class="filter-chip" onclick="filterWeeks('p2', this)">Weeks 7–12</button>
        <button type="button" class="filter-chip" onclick="filterWeeks('p3', this)">Weeks 13–18</button>
      </div>

      <div class="weeks-grid" id="weeksGrid"></div>
    </section>

    <!-- 6. Contact & Social Media -->
    <section id="contact" class="panel-card">
      <span class="kicker-label">CONNECT &amp; PROFILES</span>
      <h2 class="serif-title">Social Media &amp; Direct Contact</h2>
      <p class="section-lead">
        Replace the placeholder URLs in the HTML below with your real social media and GitHub links.
      </p>

      <div class="contact-grid">
        <a href="https://github.com/yourusername" target="_blank" rel="noopener" class="contact-card">
          <span>GitHub</span>
          <small>@yourusername &rarr;</small>
        </a>
        <a href="https://facebook.com/yourusername" target="_blank" rel="noopener" class="contact-card">
          <span>Facebook</span>
          <small>Profile &rarr;</small>
        </a>
        <a href="https://linkedin.com/in/yourusername" target="_blank" rel="noopener" class="contact-card">
          <span>LinkedIn</span>
          <small>Connect &rarr;</small>
        </a>
        <button type="button" class="contact-card" onclick="copyEmail('johanitamano@example.com')">
          <span>Copy Email</span>
          <small>johanitamano@example.com</small>
        </button>
      </div>
    </section>
  </main>

  <footer>
    CLOUDXP // TECHXP &mdash; JOHANI UMPONG TAMANO &bull; 2026
  </footer>

  <!-- Modal for Week Details -->
  <div class="modal-backdrop" id="infoModal" onclick="closeModalBackdrop(event)">
    <div class="modal-panel" role="dialog" aria-modal="true">
      <div class="modal-top">
        <div>
          <span class="kicker-label" id="modalKicker">DETAILS</span>
          <h3 class="sub-card-title" id="modalHeading">Title</h3>
        </div>
        <button type="button" class="modal-close" onclick="closeModal()">&times;</button>
      </div>
      <p id="modalText" style="font-size: 0.9rem; color: var(--text-secondary);"></p>
      <ul class="modal-list" id="modalBullets"></ul>
      <div style="display: flex; justify-content: flex-end;">
        <button type="button" class="btn-blue" onclick="closeModal()">Close</button>
      </div>
    </div>
  </div>

  <div class="toast" id="toast">Copied!</div>

  <script>
    /* ============================================================
       PROFILE PHOTO LIVE PREVIEW
       ============================================================ */
    const PHOTO_KEY = "techxp_blue_profile_photo";
    const DEFAULT_AVATAR = "https://ui-avatars.com/api/?name=Johani+Tamano&background=2563eb&color=ffffff&size=256&bold=true";

    function handlePhotoFallback(img) {
      img.onerror = null;
      img.src = DEFAULT_AVATAR;
    }

    function loadSavedPhoto() {
      const saved = localStorage.getItem(PHOTO_KEY);
      const img = document.getElementById("profilePreview");
      const resetBtn = document.getElementById("resetPhotoBtn");
      if (saved && img) {
        img.src = saved;
        if (resetBtn) resetBtn.style.display = "inline-block";
      }
    }

    function previewPhoto(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (e) {
        const img = document.getElementById("profilePreview");
        const resetBtn = document.getElementById("resetPhotoBtn");
        img.src = e.target.result;
        if (resetBtn) resetBtn.style.display = "inline-block";
        try {
          localStorage.setItem(PHOTO_KEY, e.target.result);
          showToast("Profile photo preview saved!");
        } catch (err) {
          showToast("Photo preview loaded!");
        }
      };
      reader.readAsDataURL(file);
    }

    function resetPhoto() {
      localStorage.removeItem(PHOTO_KEY);
      const img = document.getElementById("profilePreview");
      const resetBtn = document.getElementById("resetPhotoBtn");
      document.getElementById("photoInput").value = "";
      resetBtn.style.display = "none";
      img.onerror = function () { handlePhotoFallback(img); };
      img.src = "profile.jpg";
      showToast("Photo reset to default.");
    }

    /* ============================================================
       5 REQUIRED WEB APPLICATIONS
       ============================================================ */
    const webApps = [
      {
        code: "APP - 01",
        tags: ["PHP", "MySQL"],
        title: "Plant Nursery Information System",
        desc: "Web application built with PHP and MySQL for cataloging plants, managing stock availability, organizing plant care records, and storing structured relational data.",
        liveUrl: "#",
        repoUrl: "#"
      },
      {
        code: "APP - 02",
        tags: ["PHP", "MySQL"],
        title: "Volunteer Assignment Information System",
        desc: "Database-driven system for managing volunteer profiles, activity schedules, role assignments, and CRUD records backed by MySQL tables.",
        liveUrl: "#",
        repoUrl: "#"
      },
      {
        code: "APP - 03",
        tags: ["HTML", "PHP"],
        title: "Club Member Information System",
        desc: "Web application for organizing student club member records, registration workflows, form validation, and hosting deployment on CloudXP / TechXP.",
        liveUrl: "#",
        repoUrl: "#"
      },
      {
        code: "APP - 04",
        tags: ["PHP", "MySQL"],
        title: "Parking Permit Information System",
        desc: "Structured permit registration and tracking system with PDO database integration, CRUD operations, input validation, and responsive mobile views.",
        liveUrl: "#",
        repoUrl: "#"
      },
      {
        code: "APP - 05",
        tags: ["PHP", "MySQL"],
        title: "Travel Package Information System",
        desc: "Web application for managing travel packages, destinations, itineraries, and booking/inquiry records stored in a relational MySQL database.",
        liveUrl: "#",
        repoUrl: "#"
      }
    ];

    /* ============================================================
       WEEKS 1-18 ACTIVITIES (BASED ON WEB SYSTEMS & TECHNOLOGIES)
       ============================================================ */
    const weeksData = [
      {
        week: 1,
        phase: "p1",
        unit: "Foundations",
        title: "Introduction to Web Technologies",
        summary: "Explored how the web works, built first web pages, and set up foundational web development practices.",
        notes: ["How the Web Works", "Your First Web Page", "Course & workspace orientation"]
      },
      {
        week: 2,
        phase: "p1",
        unit: "Markup & Styling",
        title: "HTML Fundamentals, Forms, Tables & Media",
        summary: "Structured web content using semantic HTML elements, forms, tables, and embedded media.",
        notes: ["HTML Fundamentals", "Forms, Tables & Media", "Clean document structure"]
      },
      {
        week: 3,
        phase: "p1",
        unit: "Markup & Styling",
        title: "CSS Fundamentals & Layout (Flexbox & Grid)",
        summary: "Styled pages using core CSS rules, Flexbox alignment, and multi-column Grid layouts.",
        notes: ["CSS Fundamentals", "CSS Layout (Flexbox & Grid)", "Visual hierarchy & spacing"]
      },
      {
        week: 4,
        phase: "p1",
        unit: "Markup & Styling",
        title: "Responsive Design & Frameworks",
        summary: "Adapted interfaces across screen sizes using responsive media queries and front-end frameworks.",
        notes: ["Responsive Design & Frameworks", "Mobile & desktop adaptability", "Consistent UI components"]
      },
      {
        week: 5,
        phase: "p1",
        unit: "Client-Side Scripting",
        title: "JavaScript Fundamentals, Functions, Arrays & Objects",
        summary: "Learned core JavaScript syntax, reusable functions, arrays, and structured objects.",
        notes: ["JavaScript Fundamentals", "Functions, Arrays & Objects", "Logic & data manipulation"]
      },
      {
        week: 6,
        phase: "p1",
        unit: "Client-Side Scripting",
        title: "The DOM, Events & Asynchronous JS / Fetch",
        summary: "Connected scripts to page elements, handled user events, and worked with asynchronous requests and Fetch.",
        notes: ["The DOM & Events", "Asynchronous JS & Fetch", "Interactive client behavior"]
      },
      {
        week: 7,
        phase: "p2",
        unit: "Server-Side Programming",
        title: "PHP Fundamentals & Control Structures / Functions",
        summary: "Wrote server-side PHP logic using variables, conditionals, loops, and modular functions.",
        notes: ["PHP Fundamentals", "Control Structures & Functions", "Server-side execution flow"]
      },
      {
        week: 8,
        phase: "p2",
        unit: "Server-Side Programming",
        title: "Forms, Superglobals, Sessions & Authentication",
        summary: "Processed form submissions via PHP superglobals and managed user sessions and authentication flows.",
        notes: ["Forms & Superglobals", "Sessions & Authentication", "Request handling & state"]
      },
      {
        week: 9,
        phase: "p2",
        unit: "Database Integration",
        title: "Database Design, Data Modeling & SQL Queries",
        summary: "Modeled relational data structures and practiced writing SQL queries to retrieve and organize records.",
        notes: ["Database Design & Data Modeling", "SQL — Querying Your Data", "Tables, keys & relationships"]
      },
      {
        week: 10,
        phase: "p2",
        unit: "Database Integration",
        title: "PHP + PDO, Prepared Statements & Transactions",
        summary: "Connected PHP applications to databases using PDO, parameterized queries, and transaction handling.",
        notes: ["PHP + PDO — Connecting & CRUD", "Prepared Statements & Transactions", "Safe CRUD data operations"]
      },
      {
        week: 11,
        phase: "p2",
        unit: "Web Servers & APIs",
        title: "Web Servers (Apache/Nginx) & The HTTP Protocol",
        summary: "Studied web server configuration, virtual hosts, and HTTP request/response cycles.",
        notes: ["Web Servers — Apache/Nginx & Virtual Hosts", "The HTTP Protocol", "Status codes & headers"]
      },
      {
        week: 12,
        phase: "p2",
        unit: "Web Servers & APIs",
        title: "REST & JSON APIs",
        summary: "Worked with JSON payloads and RESTful patterns for consuming and building web APIs.",
        notes: ["REST & JSON APIs", "Consuming & Building REST APIs", "Data exchange formats"]
      },
      {
        week: 13,
        phase: "p3",
        unit: "Media & Modern Practices",
        title: "Images, Audio, Video & Frameworks / Libraries",
        summary: "Integrated rich media assets effectively and explored modern front-end/back-end frameworks and libraries.",
        notes: ["Images, Audio & Video", "Frameworks & Libraries", "Media optimization"]
      },
      {
        week: 14,
        phase: "p3",
        unit: "Media & Modern Practices",
        title: "Modern Web Concepts, Tools & Development",
        summary: "Applied contemporary development tooling, clean workflows, and modern web engineering practices.",
        notes: ["Concepts & Tools", "Modern Development", "Maintainable project structure"]
      },
      {
        week: 15,
        phase: "p3",
        unit: "Web Security",
        title: "Untrusted Input, Injection & Cross-Site Scripting (XSS)",
        summary: "Identified and mitigated common web vulnerabilities including injection attacks and cross-site scripting.",
        notes: ["Untrusted Input & Injection", "Cross-Site Scripting in Depth", "Input validation & escaping"]
      },
      {
        week: 16,
        phase: "p3",
        unit: "Web Security",
        title: "Sessions, Authentication, Hardening & Headers",
        summary: "Strengthened session security, authentication checks, server hardening, and HTTP security headers.",
        notes: ["Sessions & Authentication", "Hardening & Headers", "Defensive web practices"]
      },
      {
        week: 17,
        phase: "p3",
        unit: "Workflow & Deployment",
        title: "Version Control with Git, Debugging & Testing",
        summary: "Tracked code changes with Git, diagnosed bugs systematically, and tested application behavior.",
        notes: ["Version Control with Git", "Debugging & Testing", "Issue resolution & QA"]
      },
      {
        week: 18,
        phase: "p3",
        unit: "Workflow & Deployment",
        title: "Deployment, Performance & SEO",
        summary: "Published web projects to live hosting while optimizing load performance and search visibility.",
        notes: ["Deployment", "Performance & SEO", "Live release & verification"]
      }
    ];

    function renderWebApps() {
      const container = document.getElementById("appsList");
      container.innerHTML = webApps.map(app => `
        <article class="sub-card">
          <div class="sub-card-kicker">
            <span>${app.code}</span>
            <div class="tech-badges">
              ${app.tags.map(t => `<span class="pill-tag">${t}</span>`).join("")}
            </div>
          </div>
          <h3 class="sub-card-title">${app.title}</h3>
          <p>${app.desc}</p>
          <div class="app-actions">
            <a href="${app.liveUrl}" class="btn-blue" onclick="checkLink(event, '${app.liveUrl}', 'Live App')">Live App &rarr;</a>
            <a href="${app.repoUrl}" class="btn-outline" onclick="checkLink(event, '${app.repoUrl}', 'Repository')">Repository &rarr;</a>
          </div>
        </article>
      `).join("");
    }

    function renderWeeks(filter = "all") {
      const grid = document.getElementById("weeksGrid");
      const list = filter === "all" ? weeksData : weeksData.filter(w => w.phase === filter);
      grid.innerHTML = list.map(w => `
        <div class="week-item" onclick="openWeek(${w.week})">
          <div>
            <div class="week-item-head">
              <span>WEEK ${String(w.week).padStart(2, "0")}</span>
              <span>&#10003;</span>
            </div>
            <h4>${w.title}</h4>
          </div>
          <span>${w.unit} &bull; Tap for details</span>
        </div>
      `).join("");
    }

    function filterWeeks(phase, btn) {
      document.querySelectorAll(".filter-chip").forEach(c => c.classList.remove("active"));
      btn.classList.add("active");
      renderWeeks(phase);
    }

    function openWeek(num) {
      const item = weeksData.find(w => w.week === num);
      if (!item) return;
      document.getElementById("modalKicker").textContent = `WEEK ${String(item.week).padStart(2, "0")} // ${item.unit.toUpperCase()}`;
      document.getElementById("modalHeading").textContent = item.title;
      document.getElementById("modalText").textContent = item.summary;
      document.getElementById("modalBullets").innerHTML = item.notes.map(n => `<li>${n}</li>`).join("");
      document.getElementById("infoModal").classList.add("open");
    }

    function closeModal() {
      document.getElementById("infoModal").classList.remove("open");
    }

    function closeModalBackdrop(e) {
      if (e.target.id === "infoModal") closeModal();
    }

    function checkLink(e, url, label) {
      if (url === "#") {
        e.preventDefault();
        showToast(`Ilagay ang iyong ${label} URL sa webApps array sa code!`);
      }
    }

    function copyEmail(email) {
      navigator.clipboard?.writeText(email);
      showToast(`Copied ${email}!`);
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.add("show");
      setTimeout(() => t.classList.remove("show"), 3000);
    }

    loadSavedPhoto();
    renderWebApps();
    renderWeeks();
  </script>
</body>
</html>
