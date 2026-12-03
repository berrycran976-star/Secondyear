BridgeLab — Cable-Stayed Bridge Engineering Explorer
A bilingual (English / Myanmar) static educational website for GitHub Pages.
Files
index.html — landing page and educational content.
bridge-model.html — your original interactive Three.js model, preserved without changing its inverted-Y-shaped pylon geometry.
assets/ — reserved for images and other static assets.
Run locally
Open index.html in a modern browser. The 3D model is embedded from bridge-model.html using an iframe. Internet access is required for the original model's CDN libraries (Three.js, Tailwind CSS, Font Awesome and Google Fonts).
Publish with GitHub Pages
Create a GitHub repository, for example bridgelab.
Upload index.html, bridge-model.html, README.md, and the assets folder to the repository root.
Open Settings → Pages.
Under Build and deployment, choose Deploy from a branch.
Select the main branch and / (root), then save.
Wait for the Pages deployment to finish. Your site URL will appear in the Pages section.
Important engineering note
The supplied 3D model represents an A-shaped pylon, not an inverted Y-shaped pylon. This project intentionally keeps the original model unchanged and discusses the inverted Y form separately as an engineering concept. The 3D model is a visualization for learning, not a validated structural analysis or construction design model.
Editing content
Most page content is in index.html. The language switcher uses data-lang="en" and data-lang="my" attributes. Add matching English and Myanmar text when editing a section.
