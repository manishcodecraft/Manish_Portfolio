# Manish Portfolio

Static portfolio template based on your resume file:
`c:\Users\Manish\Downloads\manish updated imp cv.pdf`

## 💡 What to customize
1. Open `index.html`.
2. Replace placeholder text in sections: About, Experience, Projects, Skills, Contact.
3. Add links to GitHub, LinkedIn, and downloadable PDF file:
   - `<a href="/manish-updated-imp-cv.pdf" download>Download Resume</a>`
4. Update tech skills and metrics from the resume.

## 🚀 Run locally
1. In terminal:
   - `cd c:\Users\Manish\Documents\myportfolio`
   - `Live Server` extension in VS Code or `python -m http.server 8000`.
2. Open `http://localhost:8000`.

## 🧩 Deploy options

### GitHub Pages (recommended for static portfolio)
1. Create a repository called `manish-portfolio`.
2. Add files and commit:
   - `git init`
   - `git add .`
   - `git commit -m "Initial portfolio commit"`
   - `git branch -M main`
   - `git remote add origin <your-github-url>`
   - `git push -u origin main`
3. In GitHub UI, Settings > Pages > Source: `main` branch, `/ (root)`.
4. Wait 1-2 minutes, open your page.

### Netlify
1. Sign in to netlify.com.
2. New site from Git > choose your repository.
3. Build settings: none required (static site).
4. Deploy.

### Vercel
1. Sign in to vercel.com.
2. Import project from Git.
3. Select static site, root directory.
4. Deploy and copy URL.

## 🛠️ Add PDF resume to site
1. Copy `manish updated imp cv.pdf` to project folder.
2. Reference in `index.html`:
   - `<a href="manish%20updated%20imp%20cv.pdf" download>Download Resume</a>`

## ✅ Validation checklist
- [ ] Mobile responsive (small screen view)
- [ ] Name/Title + tagline filled from resume
- [ ] Experience bullets are measurable
- [ ] Project links to GitHub or live demo
- [ ] Contact email and socials are real

---

### Notes
- This template is 100% HTML/CSS/JS and works without frameworks.
- Keep the folder clean and use version control.
- When ready, share the deployed public link on your resume.
