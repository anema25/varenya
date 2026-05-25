# Varenya Website

A single-page landing site for **Varenya** — a startup in AI, Defence, and Robotics.

## Deploy to GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages** in your GitHub repo.
3. Under **Build and deployment**, select:
   - **Source:** Deploy from a branch
   - **Branch:** `main` → `/ (root)`
4. Click **Save**.
5. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

To use a custom domain (e.g. `varenya.tech`):
- Add a `CNAME` file containing your domain.
- Configure DNS with your registrar (A records to GitHub Pages IPs or a CNAME to `<username>.github.io`).

## Local Preview

Open `index.html` directly in any browser, or run a local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
