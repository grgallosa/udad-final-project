# Personal Portfolio Website

A one-page personal portfolio built with semantic HTML, Tailwind CSS (via CDN), and minimal custom CSS.

## Folder Structure

```text
.
├── index.html          # Main one-page portfolio (all 6 required sections)
├── css/
│   └── style.css       # Theme variables, custom fonts, and subtle animations
├── images/
│   ├── profile.svg     # Replace with your profile.jpg
│   ├── video-poster.svg
│   ├── project-1.svg   # Replace with your project screenshots
│   ├── project-2.svg
│   └── project-3.svg
└── videos/
    └── .gitkeep        # Drop your 30-second intro.mp4 here
```

## Before Submitting

1. **Personalize the copy** in `index.html`:
   - Update `<title>`, meta description, header name, hero tagline, and footer.
   - Write your own **About Me** story, **Currently into...** items, and personal motto.
   - Update **Skills & Tools** to reflect what you actually use.
   - Replace the 3 **Projects** with your real work (title, description, role, tools, and screenshot).
   - Update your email (`mailto:`) and social links in **Contact**.
2. **Add your media**:
   - Put a clear, well-lit profile photo in `images/profile.jpg` and update the `src` in `index.html`.
   - Put a compressed 30-second MP4 in `videos/intro.mp4` (or swap to the commented-out YouTube embed).
   - Add real screenshots for your 3 projects and update each `<img>` `src` and `alt` text.
3. **Customize the look** (optional):
   - Edit the CSS variables in `:root` inside `css/style.css` to switch to your own color palette.
   - Swap the Google Fonts `<link>` in `index.html` and `--font-display` / `--font-sans` in `css/style.css` if desired.
4. **Push to GitHub & deploy on Vercel**:
   - Create a GitHub repository named `lastname-final-project` and push this folder.
   - Import the repository into Vercel and test the live link on your phone.
