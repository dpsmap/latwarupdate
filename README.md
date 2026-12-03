# Lat War Group website

This is a static, bilingual (English/Myanmar) company profile reconstructed from the archived Lat War website. It has no build step, package installation, or backend dependency.

## Run it

1. Extract the ZIP file.
2. Open `index.html` in a modern browser. The website and its bundled images load from the extracted folder.

If your browser blocks local-file features, run a simple local server from the extracted folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser. Python 3 is required for this optional method.

The website is also hostable as a static site. The contact form prepares a message in the visitor's email app; it does not send or store messages itself. Company history, capacity figures, contact details, and photographs are presented as archived information and are not verified as current.
