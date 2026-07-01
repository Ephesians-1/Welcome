# Welcome
[index.html](https://github.com/user-attachments/files/29571817/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Welcome & Helps</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="logo">Welcome & Helps</div>
    <nav class="nav">
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#resources">Resources</a>
      <a href="#helps">Helps</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- HOME (simple and clean) -->
  <section id="home" class="section section-home">
    <div class="content">
      <h1>Welcome</h1>
      <p>
        You are welcome here. This space is designed to inform, encourage, and guide you
        toward the help you need.
      </p>
      <a href="#about" class="button">Learn More</a>
    </div>
  </section>

  <!-- ABOUT (slightly richer design) -->
  <section id="about" class="section section-about">
    <div class="content">
      <h2>About</h2>
      <p>
        This site exists to connect people with clear information, practical support,
        and hopeful direction. Our aim is that every visitor feels seen, welcomed,
        and better informed than when they arrived.
      </p>
      <p>
        Here you’ll find an overview of what we offer, resources you can use,
        and ways to reach out when you need help.
      </p>
    </div>
  </section>

  <!-- SERVICES (more visual structure) -->
  <section id="services" class="section section-services">
    <div class="content">
      <h2>Services</h2>
      <div class="cards">
        <div class="card">
          <h3>Information & Guidance</h3>
          <p>
            Clear explanations and step‑by‑step helps for common questions and needs.
          </p>
        </div>
        <div class="card">
          <h3>Personal Support</h3>
          <p>
            Opportunities to connect, ask questions, and receive encouragement.
          </p>
        </div>
        <div class="card">
          <h3>Resources & Tools</h3>
          <p>
            Printable guides, links, and materials you can use and share.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- RESOURCES (more “artistic” layout) -->
  <section id="resources" class="section section-resources">
    <div class="content">
      <h2>Resources</h2>
      <p>
        Explore helpful materials designed to inform and equip you.
      </p>
      <ul class="resource-list">
        <li><strong>Guide 1:</strong> Getting Started – A simple overview of where to begin.</li>
        <li><strong>Guide 2:</strong> Frequently Asked Questions – Short answers to common concerns.</li>
        <li><strong>Guide 3:</strong> Next Steps – Ideas for moving forward with confidence.</li>
      </ul>
    </div>
  </section>

  <!-- HELPS (practical, friendly tone) -->
  <section id="helps" class="section section-helps">
    <div class="content">
      <h2>Helps</h2>
      <p>
        This section is all about practical help. Short, clear steps you can follow.
      </p>
      <ol class="helps-list">
        <li><strong>Step 1:</strong> Identify what you need right now.</li>
        <li><strong>Step 2:</strong> Visit the Resources section for guides and tools.</li>
        <li><strong>Step 3:</strong> Reach out through the Contact section if you’d like personal support.</li>
      </ol>
    </div>
  </section>

  <!-- CONTACT (interactive form) -->
  <section id="contact" class="section section-contact">
    <div class="content">
      <h2>Contact</h2>
      <p>
        Have a question or need more information? Send a message below.
      </p>
      <form class="contact-form" action="mailto:youremail@example.com" method="post" enctype="text/plain">
        <label>
          Name
          <input type="text" name="name" required>
        </label>
        <label>
          Email
          <input type="email" name="email" required>
        </label>
        <label>
          Message
          <textarea name="message" rows="4" required></textarea>
        </label>
        <button type="submit">Send</button>
      </form>
      <p class="contact-alt">
        Or email us directly at <a href="mailto:youremail@example.com">youremail@example.com</a>.
      </p>
    </div>
  </section>

  <footer class="site-footer">
    <p>&copy; <span id="year"></span> Welcome & Helps. All rights reserved.</p>
  </footer>

  <script>
    // Set current year in footer
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
[styles.css](https://github.com/user-attachments/files/29571948/styles.css)
/* Base styles: simple and clean */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  line-height: 1.6;
  color: #222;
  background: #f7f7f9;
}

/* Header and navigation */
.site-header {
  position: sticky;
  top: 0;
  background: white;
  border-bottom: 1px solid #ddd;
  padding: 0.75rem 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 10;
}

.logo {
  font-weight: 700;
  letter-spacing: 0.05em;
}

.nav a {
  margin-left: 1rem;
  text-decoration: none;
  color: #333;
  font-size: 0.95rem;
}

.nav a:hover {
  color: #0066cc;
}

/* Sections */
.section {
  padding: 4rem 1.5rem;
}

.content {
  max-width: 900px;
  margin: 0 auto;
}

/* HOME: very simple */
.section-home {
  background: linear-gradient(135deg, #ffffff, #e6f0ff);
  text-align: center;
}

.section-home h1 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.section-home p {
  margin-bottom: 1.5rem;
  font-size: 1.1rem;
}

.button {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  background: #0066cc;
  color: white;
  text-decoration: none;
  border-radius: 999px;
  font-size: 0.95rem;
}

.button:hover {
  background: #004f99;
}

/* ABOUT: slightly richer */
.section-about {
  background: #ffffff;
}

.section-about h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.section-about p + p {
  margin-top: 0.75rem;
}

/* SERVICES: card layout */
.section-services {
  background: #f0f4ff;
}

.section-services h2 {
  font-size: 2rem;
  margin-bottom: 1.5rem;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
}

.card {
  background: white;
  border-radius: 0.75rem;
  padding: 1.25rem;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.06);
}

.card h3 {
  margin-bottom: 0.5rem;
}

/* RESOURCES: more “artistic” feel */
.section-resources {
  background: radial-gradient(circle at top left, #ffe9d6, #fffaf3);
}

.section-resources h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.resource-list {
  list-style: none;
  margin-top: 1rem;
}

.resource-list li {
  margin-bottom: 0.75rem;
  padding: 0.75rem 1rem;
  border-left: 4px solid #ff9a3c;
  background: rgba(255, 255, 255, 0.7);
  border-radius: 0.5rem;
}

/* HELPS: ordered list, clear steps */
.section-helps {
  background: #ffffff;
}

.section-helps h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.helps-list {
  margin-top: 1rem;
  padding-left: 1.25rem;
}

.helps-list li {
  margin-bottom: 0.75rem;
}

/* CONTACT: interactive form */
.section-contact {
  background: #e8f9f0;
}

.section-contact h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.contact-form {
  display: grid;
  gap: 0.75rem;
  margin-top: 1rem;
  max-width: 500px;
}

.contact-form label {
  display: flex;
  flex-direction: column;
  font-size: 0.95rem;
}

.contact-form input,
.contact-form textarea {
  margin-top: 0.25rem;
  padding: 0.5rem;
  border-radius: 0.4rem;
  border: 1px solid #bbb;
  font: inherit;
}

.contact-form button {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 999px;
  background: #009966;
  color: white;
  font-size: 0.95rem;
  cursor: pointer;
}

.contact-form button:hover {
  background: #007a52;
}

.contact-alt {
  margin-top: 1rem;
  font-size: 0.9rem;
}

/* Footer */
.site-footer {
  text-align: center;
  padding: 1.5rem;
  font-size: 0.85rem;
  color: #666;
  background: #ffffff;
  border-top: 1px solid #ddd;
}

/* Responsive tweaks */
@media (max-width: 600px) {
  .nav {
    display: flex;
    flex-wrap: wrap;
  }

  .nav a {
    margin: 0.25rem 0.5rem;
  }

  .section {
    padding: 3rem 1rem;
  }
}
