# Customizing PDF.js

To use your own PDF.js viewer, put it in your template:

```
templates/<template>/html/plg_content_pdfviewer/assets/pdfjs
```

When `web/viewer.html` exists there, it is used instead of the bundled viewer. An update of the extension does not update your override.
