# Tanatos Studio - PSD to HTML

A one-page website template for a design studio called "Tanatos Studio".
It was made from a PSD design using HTML, CSS and Bootstrap 3.

## Background

- This was made in 2017 in the LEDP program.
- It is a PSD to HTML practice file.
- **This is only for front-end practice. It is not a professional project.**

## Page sections

- Banner with logo, "We Design Things" and a "Hire Us" button
- Our Works with 3 images and a "Show More" button
- Our Team with 4 member cards
- Contact form ("Say Hello")
- Footer with copyright

Elements animate in as you scroll (WOW.js and animate.css).

## Tech stack

All libraries are saved in the repo. There is no build step and no package manager.

- HTML5 and CSS3
- Bootstrap 3.3.7
- jQuery 3.2.1
- Font Awesome 4.7.0
- animate.css 3.5.2
- WOW.js 1.1.3
- Custom styles in `css/style.css` (WOW.js starts from a small script in `index.html`)

## Project structure

```
.
├── index.html    # the only page
├── css/          # bootstrap, font-awesome, animate, style
├── js/           # jquery, bootstrap, wow
├── fonts/        # Font Awesome fonts
├── images/       # page images
└── docs/         # project docs and tasks
```

## Getting started

You do not need to install or build anything.

1. Download or clone this repo.
2. Open `index.html` in your browser.

Or run a small local server in the project folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Known issues

- The contact form does not send data anywhere, and its password field shows plain text.
- The "Hire Us" and "Show More" buttons and the down arrow do nothing.
- Images have no `alt` text.
- Some images are very large (about 2.4 MB in total).

See the full list in [docs/tasks/index.md](docs/tasks/index.md).

## AI / Agent docs

- [AGENTS.md](AGENTS.md) - rules and quick guide for AI assistants
- [docs/index.md](docs/index.md) - project documentation

## License

This repo has no LICENSE file, so no license is given for the custom code.
The included libraries keep their own licenses, as written in their file headers.
