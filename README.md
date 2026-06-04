# Vaigo / Vaigotaku Personal Networking Site

This is a minimal personal networking website for Vaigo / Vaigotaku. It is designed to help visitors quickly understand who you are, what you are working on, how they can collaborate with you, how they can support your work, and how they can contact you.

The site uses only plain HTML and CSS:

- `index.html` contains the page content and links.
- `styles.css` contains the visual design and responsive layout.
- No JavaScript or frameworks are required.

## How to edit the content

Open `index.html` in any text editor. The file includes HTML comments that point out the main sections and explain what to update.

Common edits:

- Change the name, subtitle, or description in the hero section.
- Update bullets in "What I'm working on", "Talk to me if", and "Current asks".
- Add or remove cards in "RFPs & Project Ideas" or "Projects / activities".
- Replace placeholder contact and profile links with real links.

To change colors, spacing, or layout, open `styles.css`. The most important design values are near the top inside the `:root` block.

## Placeholder links to replace

Search for these placeholder values in `index.html`:

- `your-email@example.com`
- `https://example.com/donate`
- `https://example.com/feedback`
- `https://example.com/suggest-project`
- `https://example.com/linkedin`
- `https://example.com/twitter`
- `https://example.com/github`
- `https://example.com/forum`
- `https://example.com/calendar`

Suggested replacements:

- Contact email: your real email address.
- Donate link: your donation page, Stripe link, Open Collective, GitHub Sponsors, or similar.
- Anonymous feedback: a Tally, Fillout, Google Form, or similar.
- Calendar link: Calendly, SavvyCal, Google Calendar appointment page, or similar.

## Preview locally

Because this is a static site, you can open `index.html` directly in your browser.

You can also run a simple local server from this folder:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html`, `styles.css`, and `README.md` to the repository root.
3. In GitHub, go to the repository's **Settings**.
4. Open **Pages** in the sidebar.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the `/root` folder.
7. Save the settings.

GitHub will publish the site and show you the public URL, usually after a minute or two.
