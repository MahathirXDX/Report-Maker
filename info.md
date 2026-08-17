# CSE Lab Report Builder

A single-page, no-backend web app that lets students fill in a lab report cover sheet and any number of experiment pages, then export the whole thing as one polished PDF — right from the browser.

**Live idea:** fill the form once → add experiment pages as needed → click **Create Your Lab Report** → download a ready-to-submit PDF.

## ✨ Features

- **Cover page generator**
  - University logo upload, university name, department
  - Lab report title, course code, course title, semester/term
  - Student info: name, ID, batch, email, submission date, contact number
  - Marks obtained, course teacher name
  - Student signature — either typed (rendered in a handwriting-style font) or uploaded as an image
  - Teacher signature image upload

- **Dynamic experiment pages**
  - Click **"+ Add Experiment"** to add as many experiment/problem pages as needed
  - Each page includes: task number, experiment name, objective, source code, and output
  - Output can be typed as text or uploaded as a screenshot image
  - Pages can be individually removed, and are auto-renumbered

- **One-click PDF export**
  - Renders the cover page + every experiment page into a single multi-page PDF
  - Shows live progress ("Rendering page X of Y…") while generating
  - Produces a downloadable PDF named after the student

- **Privacy-friendly**
  - Everything runs client-side in the browser — no file or data is uploaded to any server

## 🛠️ Built With

- Plain HTML, CSS, and vanilla JavaScript (no framework/build step)
- [html2canvas](https://html2canvas.hertzen.com/) — captures each formatted page as an image
- [jsPDF](https://github.com/parallax/jsPDF) — assembles the captured pages into a downloadable PDF
- Google Fonts: Playfair Display, Inter, JetBrains Mono, Caveat

## 🚀 Usage

Just open `index.html` in a browser — no installation, server, or build step required.

1. Fill in the **Cover Page** section.
2. Add one or more **Experiment** sections with objective, code, and output.
3. Click **Create Your Lab Report**.
4. Download the generated PDF.

## 👤 Author

Made with ❤️ by **Mahathir**
Email: mahathir.cox787@gmail.com
