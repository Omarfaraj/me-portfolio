# Faraj Omar Okech — Portfolio

Dual-mode personal portfolio (**Builder Mode** / **Breaker Mode**) built as a single zero-build static file (`index.html`).

## Customize

Open `index.html` and update the `SITE_CONFIG` block near the top of the `<script>` tag:

```js
const SITE_CONFIG = {
  email: 'your-real-email@domain.com',
  githubUrl: 'https://github.com/your-handle',
  linkedinUrl: 'https://linkedin.com/in/your-handle',
};
```

You can also edit project details directly inside `CASE_STUDIES`.

## Preview Locally

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
