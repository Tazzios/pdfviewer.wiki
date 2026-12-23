# URL parameters and search

## URL parameters

Link to a page with an embedded PDF and add parameters (PDF.js viewer only):

```
?page=10&pagemode=bookmarks&zoom=page-height
?search=word1%20word2&phrase=true
```

`page`, `search`, `phrase`, `nameddest`, `zoom` and `pagemode` are supported.

## Priority

When page, search and destination are set in more than one place, the first one wins:

1. Smart Search highlight
2. URL `search`
3. URL `nameddest`
4. URL `page`
5. Tag `search`
6. Tag `nameddest`
7. Tag `page`

If the browser keeps showing an old page number, reload with Ctrl+F5.

## Make PDFs searchable

Smart Search does not read the PDF itself. Create a custom text field (large PDFs may need several), paste the text of the PDF into it, and Smart Search finds it. The highlighted word is then searched in the viewer.
