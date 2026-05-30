# Payment Gateway — Matrix Terminal Checkout

A single-file, retro **matrix-terminal** styled checkout page. It opens with an
animated login gate, then "boots" a real terminal session that ends in a button
redirecting the visitor to a **hosted PayPal payment link**. Everything runs in
the browser — no build step, no backend, no dependencies.

![tech](https://img.shields.io/badge/HTML-static-00ff41?style=flat-square)
![css](https://img.shields.io/badge/CSS-vanilla-00ff41?style=flat-square)
![js](https://img.shields.io/badge/JavaScript-no--deps-00ff41?style=flat-square)

---

## Features

- **Matrix rain** animation rendered on a left-side `<canvas>` panel.
- **Typed terminal animation** — commands type themselves out, character by character, with a blinking cursor.
- **Login gate** that unlocks the checkout view.
- **PayPal redirect** — the final step links out to a PayPal-hosted payment page, so card details are entered on PayPal's own secure site, never here.
- **Responsive** — the matrix panel collapses on narrow / mobile screens so the form stays usable.
- **Zero dependencies** — one `index.html` file, plain HTML/CSS/JS.

---

## Demo login

The login is a front-end-only gate (see the security note below). Default values:

| Field      | Value        |
| ---------- | ------------ |
| username   | `kali`       |
| access key | `Kali@5585`  |

---

## Run locally

Just open the file — no server required:

```bash
# clone, then open in a browser
open index.html        # macOS
# or
xdg-open index.html    # Linux
# or simply double-click the file
```

---

## Deploy with GitHub Pages

1. Make sure the file is named **`index.html`** and is in the repo root.
2. Go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then **Save**.
5. Wait ~1–2 minutes. Your site goes live at:
   `https://<your-username>.github.io/<repo-name>/`

---

## Customize

| What                | Where to change it                                                        |
| ------------------- | ------------------------------------------------------------------------- |
| PayPal link         | The `PAYPAL_URL` constant in the `<script>` block                         |
| Login credentials   | The `VALID_USER` and `VALID_KEY` constants in the `<script>` block        |
| Colors / theme      | The CSS variables in `:root` (`--green`, `--bg`, `--dim`, etc.)           |
| Terminal commands   | The `script` array — each entry is a typed command or an output line      |
| Matrix density/speed| `fontSize` and the `setInterval(drawMatrix, 50)` timing                    |

---

## Security note

This page is a **theme / demo**, not a security layer:

- The login check runs entirely in the browser. On any hosted site, anyone can
  open **View Source** and read the credentials. Treat the gate as decoration.
- A real login that can't be bypassed must be validated on a **server**, not in
  the page.
- This page never collects card numbers or PayPal logins — all payment and
  authentication happen on PayPal's own site. **Do not** modify it to capture
  anyone's PayPal credentials.
- If you take real payments, make it clear who you are and what you're selling
  so visitors know the page is legitimately yours.

---

## License

Free to use and modify. Add a license of your choice (e.g. MIT) if you plan to
share it.
