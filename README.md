# Ajay Kumar Reddy Jambula — Portfolio Website

A responsive, accessible, single-page portfolio built with plain HTML, CSS, and JavaScript. It does not need a framework or build system.

## Files

```text
ajay-portfolio/
├── index.html
├── styles.css
├── script.js
├── README.md
├── CUSTOMIZATION_CHECKLIST.md
└── assets/
    └── Ajay_Kumar_Reddy_Jambula_Resume.pdf
```

## 1. Open the project

1. Install Visual Studio Code.
2. Extract the ZIP file.
3. Open Visual Studio Code.
4. Choose **File → Open Folder**.
5. Select the `ajay-portfolio` folder.

## 2. Run it locally

### Option A — VS Code Live Server

1. Open the Extensions panel in VS Code.
2. Search for **Live Server** by Ritwick Dey.
3. Install it.
4. Right-click `index.html`.
5. Select **Open with Live Server**.

### Option B — Python

Open a terminal inside the portfolio folder and run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

## 3. Customize the content

Open `index.html` and edit the text inside each section:

- Hero: title, introduction, location, and links.
- About: professional story and strengths.
- Skills: remove tools you cannot discuss confidently in an interview.
- Experience: keep bullets focused on actions, technologies, and measurable outcomes.
- Projects: add repository links, screenshots, architecture, and demo links.
- Education and certification: verify dates and credential URLs.
- Contact: use a professional email and LinkedIn profile.

## 4. Add project screenshots

1. Create an `assets/images` folder.
2. Add optimized `.webp` or `.jpg` screenshots.
3. In each project card, add:

```html
<img src="assets/images/project-name.webp" alt="Screenshot of the project dashboard" />
```

Keep each image under roughly 300–500 KB where possible.

## 5. Add GitHub and live-demo buttons

Inside a project card, below the technology tags, add:

```html
<div class="hero-actions">
  <a class="button button-primary" href="YOUR_REPOSITORY_URL" target="_blank" rel="noopener noreferrer">View code</a>
  <a class="button button-secondary" href="YOUR_LIVE_DEMO_URL" target="_blank" rel="noopener noreferrer">Live demo</a>
</div>
```

Only add a live-demo button when the deployment works reliably.

## 6. Publish with GitHub Pages

### Create the repository

1. Sign in to GitHub.
2. Click **New repository**.
3. Name it `portfolio` or `ajay-portfolio`.
4. Keep it public so GitHub Pages can serve it on a free account.
5. Do not initialize it with another README if this folder already contains one.

### Upload with Git

Run these commands inside the project folder:

```bash
git init
git add .
git commit -m "Create personal portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

### Enable GitHub Pages

1. Open the repository on GitHub.
2. Select **Settings**.
3. Select **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`.
6. Save.
7. Wait a few minutes for the website URL to appear.

Your URL will usually look like:

```text
https://YOUR_USERNAME.github.io/portfolio/
```

## 7. Use a custom domain later

Buy a domain only after the GitHub Pages site works. A simple option is `ajayjambula.dev` or a similar available name. Configure the domain in GitHub Pages and update the DNS records through the domain provider.

## 8. Keep it professional

- Do not show your phone number publicly unless necessary.
- Do not publish patient data, confidential employer code, API keys, passwords, or private datasets.
- Add evidence for technical claims: code, screenshots, diagrams, tests, metrics, and demos.
- Update the portfolio whenever you finish a meaningful project or gain a new role.
- Test the site on mobile and desktop before sharing it with recruiters.

## 9. Recommended project repository structure

```text
project-name/
├── README.md
├── src/
├── tests/
├── requirements.txt or package.json
├── .gitignore
├── screenshots/
└── architecture-diagram.png
```

A strong project README should include: problem, users, features, architecture, technology choices, setup instructions, API examples, tests, screenshots, limitations, and next steps.
