# Lexora — Translate Anything

A free, no-login translator that works by **typing**, **speaking**, or pointing your **camera** at text. Built with plain HTML, CSS and JavaScript, with strong support for Indian regional languages.

**Live demo:** https://lexora-translate-anything.vercel.app/

---

## Screenshots

**Home page: type, speak, or use your camera**

![Lexora home page translating English to Hindi](screenshots/home.png)

**Translating English to Malayalam**

![Lexora translating "Where is the nearest bus stop?" from English to Malayalam](screenshots/translate.png)

---

## Features

- **Type mode:** live translation as you type (debounced), with swap-languages, copy, clear and text-to-speech.
- **Voice mode:** speak in your chosen language and get an instant translation you can listen to or copy.
- **Camera mode:** capture text from a photo using OCR and translate it.
- **Auto-detect:** optional source-language detection.
- **Recent translations:** the last few translations are saved in your browser so you can reload or delete them.
- **Responsive dark UI** that works on desktop and mobile.
- **No sign-up, no backend, no tracking.**

## Supported languages

Tamil, Telugu, Hindi, Kannada, Malayalam, Bengali, Marathi, Gujarati, Punjabi, Odia, Urdu, English, Spanish, French, German, Chinese, Japanese, Arabic, Russian and Portuguese.

## How it works

| Feature | Technology |
| --- | --- |
| Translation | [MyMemory Translation API](https://mymemory.translated.net/doc/spec.php) |
| Voice input | Web Speech API (`SpeechRecognition`) |
| Text-to-speech | Web Speech API (`SpeechSynthesis`) |
| Camera + OCR | `getUserMedia` + [Tesseract.js](https://github.com/naptha/tesseract.js) (loaded on demand from jsDelivr) |
| History | Browser `localStorage` (never sent to a server) |
| Fonts | Google Fonts (Inter, Space Grotesk) |

There is no build step and no dependencies to install. The whole app is a single `index.html` file.

## Run locally

Clone the repo and open `index.html` in your browser:

```bash
git clone https://github.com/<your-username>/lexora.git
cd lexora
```

Voice and camera features need a secure context (HTTPS or `localhost`), so for full functionality serve the folder with a local server instead of opening the file directly:

```bash
# Python 3
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Lexora is a static site, so it deploys anywhere that serves static files.

**Vercel (current host):**

1. Push this repository to GitHub.
2. Import it at [vercel.com/new](https://vercel.com/new).
3. Leave the framework preset as **Other**, with no build command and no output directory.
4. Click **Deploy**.

GitHub Pages and Netlify also work with no configuration.

## Browser support and limitations

- **Voice input** works best in Chrome and other Chromium-based browsers. Support elsewhere is limited.
- **Text-to-speech** quality depends on the voices installed on your device. Some Indian languages may have no voice on certain systems.
- **Camera OCR** needs camera permission and an internet connection (to download the OCR engine and language data). Accuracy depends on image quality and lighting.
- **Translation limits:** the free MyMemory API caps how much text can be sent per request and per day for anonymous users, so very long text or heavy use may return an error.
- Input in the text box is limited to 1000 characters.

## Project structure

```
lexora/
├── index.html        # The entire app (HTML, CSS and JavaScript)
├── screenshots/      # Images used in this README
│   ├── home.png
│   └── translate.png
├── README.md
├── LICENSE
└── .gitignore
```

## Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you would like to change.

## License

Released under the [MIT License](LICENSE).

## Author

Made by **Nivedit Mohan**.

