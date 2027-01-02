# Markdown Studio

**Convert images and PDF documents into Markdown using local AI.**

[![Live Website](https://img.shields.io/badge/Live%20Demo-Visit%20Website-FF6B35?style=for-the-badge)](https://md-khadimul-islam.github.io/markdown-studio/)

Markdown Studio is a browser-based tool that converts images and PDF documents into editable Markdown using [Ollama](https://ollama.com/). It is designed to make extracting text, preserving document structure, and generating Markdown easier.

## ✨ Features

- **Image to Markdown:** Convert PNG, JPG, and WEBP images.
- **PDF to Markdown:** Process PDF documents page by page.
- **AI-powered recognition:** Uses Ollama vision models.
- **Editable output:** Edit generated Markdown directly in the browser.
- **Copy to clipboard:** Copy the generated Markdown.
- **Download Markdown:** Export your result as a `README.md` file.
- **Multiple file support:** Upload multiple images and PDF documents.
- **Dark and light themes:** Switch between visual themes.
- **Local AI processing:** Send documents to your own Ollama instance rather than a hosted AI API.

## 🚀 Live Demo

**[Open Markdown Studio](https://md-khadimul-islam.github.io/markdown-studio/)**

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layout |
| JavaScript | Application functionality |
| Ollama | Local AI inference |
| Qwen2.5-VL | Image and document understanding |
| PDF.js | PDF page rendering |
| GitHub Pages | Website hosting |
| Google Analytics | Website visitor analytics |

## 📋 Requirements

To use AI conversion, you need:

- A modern web browser.
- [Ollama](https://ollama.com/) installed on your computer.
- A compatible vision model.
- An active Ollama server.

### Recommended AI Model

This project uses:

```bash
ollama pull qwen2.5vl:3b
```

You can check your installed models using:

```bash
ollama list
```

## ⚙️ Setup Ollama

1. Install Ollama from [ollama.com](https://ollama.com/).
2. Download the recommended vision model:

   ```bash
   ollama pull qwen2.5vl:3b
   ```

3. Start the Ollama server:

   ```bash
   ollama serve
   ```

4. Open Markdown Studio.
5. Configure the Ollama endpoint:

   ```text
   http://localhost:11434
   ```

6. Select your installed vision model.
7. Upload an image or PDF and start converting.

**Important:** When accessing the website through GitHub Pages, Ollama must allow requests from the website's origin through its CORS configuration (`OLLAMA_ORIGINS`).

## 📖 How to Use

1. Visit [Markdown Studio](https://md-khadimul-islam.github.io/markdown-studio/).
2. Upload one or more images or PDF files.
3. Configure your Ollama model and endpoint.
4. Start the conversion.
5. Review and edit the generated Markdown.
6. Copy the output or download it as a Markdown file.

## 📄 PDF Processing

PDF documents are processed page by page:

1. PDF.js renders each page into an image.
2. The rendered page is sent to Ollama.
3. The vision model recognizes the text and document structure.
4. The recognized content is generated as Markdown.

Complex diagrams, tables, and low-resolution documents may require manual correction.

## 🔒 Privacy

Markdown Studio is a static website hosted on GitHub Pages.

- The website does not provide a shared AI backend.
- Conversion requests are sent to the Ollama endpoint configured in the browser.
- With the default `localhost` endpoint, each visitor uses their own computer's Ollama server.
- Uploaded documents are processed locally by that Ollama instance rather than being sent to a centralized conversion server.
- Google Analytics is used for website analytics.

**Note:** The privacy characteristics depend on the configured Ollama endpoint and its environment.

## ❓ Troubleshooting

### Ollama connection failed

- Make sure Ollama is running.
- Check that the endpoint is correct.
- Verify that your browser can access the Ollama server.
- Check the `OLLAMA_ORIGINS` configuration.

### Model not found

Run:

```bash
ollama pull qwen2.5vl:3b
```

### PDF conversion problems

- Try a clearer PDF.
- Check whether the document contains scanned pages.
- Complex diagrams and tables may not be recognized perfectly.
- Review the generated Markdown before using it.

### Clipboard not working

Check browser clipboard permissions and make sure the website is running in a secure context.

## 🌐 Repository

GitHub: [md-khadimul-islam/markdown-studio](https://github.com/md-khadimul-islam/markdown-studio)

Live Website: [Markdown Studio](https://md-khadimul-islam.github.io/markdown-studio/)

## 👨‍💻 Author

**Md. Khadimul Islam**

- GitHub: [@md-khadimul-islam](https://github.com/md-khadimul-islam)
- LinkedIn: [@thekhadimul](https://www.linkedin.com/in/thekhadimul/)

---

<p align="center">
  Made with ❤️ by Md. Khadimul Islam
</p>