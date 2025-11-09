# Self-Hosted Google Fonts Mirror (GStatic-Compatible)

> A special fork of Google Fonts designed for easy, privacy-first self-hosting by mirroring the exact file path structure of Google's `fonts.gstatic.com` CDN.

---

## ❔ What is this?

This repository is not just a collection of font files. It is a meticulous mirror of the web-optimized fonts (like WOFF2) organized into the same directory structure (e.g., `s/roboto/v30/...`) that Google's font API uses.

When you request a font from Google, like `https://fonts.googleapis.com/css2?family=Roboto`, Google serves you a CSS file. Inside that CSS, the `src` property for the font files points to `https://fonts.gstatic.com`.

This repository contains those `s/...` directories and files, allowing you to act as your own `fonts.gstatic.com` and self-host your fonts with minimal effort.

## ✨ Key Features

* **`gstatic.com` Path Compatibility:** The primary feature. All font files are located at the exact paths Google's CSS expects.
* **Easy Self-Hosting:** Host this entire directory on your own server or CDN.
* **Privacy-First:** Serve fonts directly from your domain, eliminating requests to Google and enhancing user privacy (GDPR-friendly).
* **Performance:** Serve fonts from your own domain, which can reduce DNS lookups and leverage your existing HTTP/2 connection.
* **Offline Development:** Perfect for local development environments with no internet access.

## 🚀 How to Use

The goal is to serve the fonts yourself, which involves two steps:
1.  **Get the CSS** from Google.
2.  **Point the CSS** to your self-hosted font files.

---

### Step 1: Host These Font Files

Clone or download this repository and place its contents on your web server, CDN, or object storage.

**Example:**
Let's say you upload the contents of this repo to a directory on your server, making it available at:
`https://your-domain.com/google-fonts/`

When you visit `https://your-domain.com/google-fonts/s/roboto/v30/KFOmCnqEu92Fr1Mu4mxK.woff2`, you should see the font file.

---

### Step 2: Get and Modify the Google Fonts CSS

You cannot use the `<link>` from Google directly, as it will always point to their server. You must download the CSS and serve it yourself.

1.  **Get the CSS:** In your browser, visit the Google Fonts API URL for the fonts you need.
    * *Example URL:* `https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&family=Lato&display=swap`
    * **Important:** You **must** set your browser's **User-Agent** to look like a modern browser (e.g., Chrome) to get the `woff2` format. The easiest way is to just open this URL in your regular Chrome/Firefox browser.

2.  **Save the CSS:** Copy the entire CSS text from your browser and save it to a new file in your project, for example: `my-fonts.css`.

3.  **Find & Replace:** Open your new `my-fonts.css` file. Do a global "Find and Replace":
    * **Find:** `https://fonts.gstatic.com`
    * **Replace:** `https://your-domain.com/google-fonts` (or whatever path you used in Step 1)

    Your CSS `src` paths should now look like this:
    ```css
    /* Before */
    src: url([https://fonts.gstatic.com/s/roboto/v30/KFOmCnqEu92Fr1Mu4mxK.woff2](https://fonts.gstatic.com/s/roboto/v30/KFOmCnqEu92Fr1Mu4mxK.woff2)) format('woff2');

    /* After */
    src: url([https://your-domain.com/google-fonts/s/roboto/v30/KFOmCnqEu92Fr1Mu4mxK.woff2](https://your-domain.com/google-fonts/s/roboto/v30/KFOmCnqEu92Fr1Mu4mxK.woff2)) format('woff2');
    ```

    **Pro-Tip:** If you host the fonts on the *same domain* as your CSS, you can use a relative path (e.g., replace with `/google-fonts`) to save even more bytes.

4.  **Link Your Local CSS:** In your website's `<head>`, link to your new local CSS file instead of the Google Fonts one.
    ```html
    <link href="/path/to/my-fonts.css" rel="stylesheet">
    ```

That's it! Your website now serves Google Fonts 100% from your own server.

## 📄 License & Acknowledgements

* All fonts in this repository are from the [Google Fonts project](https://fonts.google.com/).
* The fonts themselves are licensed under their respective licenses (most commonly the **Open Font License**).
* The code and structure of this repository itself are available under the [MIT License](LICENSE.md). (Or your chosen license).