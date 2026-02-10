

This is a small, playful two‑page Valentine mini‑site I built using only HTML, CSS, and a tiny bit of JavaScript.  
The goal is simple: ask someone to be my Valentine in a fun way, and also appreciate them as a friend with a sweet prayer for their life.

---

## 🌸 Pages

- **`Index.html`** – Main Valentine page with:
  - Animated pink/red/purple gradient background
  - Floating heart animations
  - Big heading: **“Will You Be My Valentine?”**
  - Sweet, customizable message
  - Two buttons:
    - **“YES! 💕”** – shows a celebration message and heart “confetti”
    - **“Maybe... 🤔”** – playfully dodges away when you try to click it
  - A link to the appreciation page (multi‑page feel)

- **`appreciation.html`** – Appreciation & prayer page with:
  - Soft pastel background and card layout
  - A heartfelt thank‑you note for their friendship
  - A short prayer asking God to grant their wishes, long healthy life, and joy
  - Button to go back to the main Valentine page

---

## ✨ Features

- **Animated gradient background** (pink, red, purple tones)
- **Floating hearts** created with pure CSS
- **Glowing / pulsing main heading** using keyframe animations
- **Playful buttons**:
  - YES button triggers a sweet success message + floating emoji hearts
  - Maybe button randomly moves away on hover/click/focus
- **Minimal JavaScript** – only used for:
  - YES celebration text + heart burst
  - Moving the “Maybe” button to random positions inside the card
- **Mobile‑responsive** – layout shrinks nicely and buttons become full‑width on small screens
- **Multi‑page flow** – simple navigation between main Valentine page and appreciation page

---

## 🚀 How to Run It

No build step, no dependencies:

1. Download or clone the project folder.
2. Open `Index.html` in your browser (Chrome, Firefox, Safari, Edge, etc.).
3. Click around and enjoy the interactions.

To share it with your crush, you can:
- Host it on a static host (e.g. GitHub Pages, Netlify, Vercel), or
- Send them the `Index.html` file and ask them to open it in a browser.

---

## 🧡 Customizing the Text

You should **definitely** change the text to match your own feelings and story.

### 1. Main Valentine Message (`Index.html`)

Look for the comment:

```html
<!-- PERSONAL MESSAGE: Replace the text below with your own words. -->
```

Then edit the `<p class="message">...</p>` content:
- Change the story
- Adjust the tone (cute, funny, deep, etc.)
- Keep the structure with `<br />` if you like the spacing

### 2. Appreciation & Prayer (`appreciation.html`)

Inside `.message` there are three `<p>` paragraphs:
- First: thanking them for friendship
- Second: praying for their wishes and protection
- Third: praying for long life, joy, and peace

Feel free to:
- Add inside jokes
- Mention specific memories
- Change the prayer wording to match your faith and style

### 3. Your Name & Signature

In `appreciation.html`:

```html
<span class="name">Mkonzo Shirlean</span>
```

Change this to your name if someone else is using this as a template.

---

## 🎨 Styling Tweaks

All the main colors are at the top of each file in the `:root` CSS variables.

In `Index.html`:

```css
:root {
  --pink: #ff9ecb;
  --pink-deep: #ff4b8b;
  --red: #ff3366;
  --purple: #b57bff;
  /* ... */
}
```

You can:
- Change these hex values to adjust the vibe (more red, more purple, etc.).
- Play with the gradient in the `body` background.

In `appreciation.html`, you’ll see:

```css
:root {
  --bg1: #ffe9f3;
  --bg2: #ffd1e3;
  --bg3: #e5deff;
  --accent: #ff6b9c;
  --accent-deep: #ff3b6b;
  /* ... */
}
```

Update those for a different pastel theme if you want.

---

## 📁 File Structure

```text
.
├── Index.html         # Main Valentine page (question + buttons)
├── appreciation.html  # Appreciation & prayer page
└── README.md          # This file
```

---

## 🛠 Technologies Used

- **HTML5** – semantic structure
- **CSS3** – gradients, keyframes, responsive layout, and heart shapes
- **Vanilla JavaScript** – lightweight interactions (no frameworks)
- **Google Fonts** – Great Vibes (romantic cursive) + Poppins

---

## ❤️ Notes

- This is meant to be **simple, cute, and personal**, not over‑engineered.
- Always personalize the words so they sound like you.
- Use it kindly and respectfully – hearts are fun, but real feelings matter more. 💌

If you want to extend it, you can add:
- A gallery of memories
- A playlist section (link to Spotify/YouTube)
- A little timeline of how you became friends

For now, it’s a sweet two‑page Valentine experience ready to share. 💖
