# C Programming Portfolio

**Youssef Ben Halima — Computer Engineering Student at ENICarthage, Tunisia**

A collection of four interactive projects that combine C programming, algorithmic problem-solving and modern web interfaces. Computational routines written in C run directly in the browser through WebAssembly (Wasm).

## Live demo

[Open the portfolio](https://benhalimayoussef1-del.github.io/protfolio-c/) (available once GitHub Pages is deployed).

## Projects

| Project | Description |
| --- | --- |
| [CAlgo Studio](CAlgo-Studio/) | 22 interactive exercises covering arrays, sorting, searching, matrices and algorithm visualization. |
| [Invoice Manager C](Invoice-Manager-C/) | Invoice management, VAT and total calculations, and customer-level summaries. |
| [Student Manager C](Student-Manager-C/) | Student records, grade averages, rankings and birth-date sorting. |
| [Automotive Manager C](Automotive-Manager-C/) | Vehicle records, maintenance expenses and service-cost comparisons. |

### Application previews

| CAlgo Studio | Invoice Manager C |
| --- | --- |
| ![Algorithm visualization](CAlgo-Studio/preview.png) | ![Invoice dashboard](Invoice-Manager-C/preview.png) |

| Student Manager C | Automotive Manager C |
| --- | --- |
| ![Student dashboard](Student-Manager-C/preview.png) | ![Vehicle dashboard](Automotive-Manager-C/preview.png) |

## Technologies

- **C and WebAssembly** — numerical operations and algorithm implementations.
- **HTML5, CSS and JavaScript** — responsive interfaces, interactive visualizations and input validation.
- **Zig** — compilation of the C routines to WebAssembly.
- **Browser localStorage and JSON** — local persistence and data export for the management applications.
- **GitHub Pages** — static hosting without a dedicated application server.

## Architecture

    Browser interface (HTML / CSS / JavaScript)
                   |
                   v
          C routines (WebAssembly)
                   |
                   v
          Results and visualizations

The management applications also use browser localStorage to retain sample records on the same device. The user interface supports French and English.

## Run locally

1. Download or clone this repository.
2. Open `index.html` at the root in a modern browser.
3. Select one of the four projects.

The deployed HTML files include their compiled WebAssembly modules. No server installation is required to run these demonstrations.

## Deployment

The portfolio uses relative links so it can be hosted under a GitHub Pages project URL. In the repository settings, configure Pages to publish from the `main` branch and the root directory.

## Security and limitations

These applications are educational demonstrations. The management projects use fictional records, browser-local storage and unencrypted JSON exports. They do not provide user authentication or a shared database. Do not enter confidential or personal information. A preliminary code review has been performed, but a comprehensive security audit and production hardening remain future work.

## About me

I am a computer engineering student at ENICarthage interested in software engineering, algorithms, cloud computing, DevOps and cybersecurity. This portfolio documents my progress in connecting low-level programming with practical web applications.

[GitHub profile](https://github.com/benhalimayoussef1-del)
