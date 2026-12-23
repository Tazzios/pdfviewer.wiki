# Tags and parameters

```
{pdfviewer file=/documents/file.pdf style=popup linktext="Read the manual"}
```

Use double quotes around values that contain a space. A parameter in a tag overrules the [plugin setting](Settings).

## Source

| Parameter | Value |
|---|---|
| `file=` | Path on your site (`/documents/file.pdf`) or a full URL. Another domain does not work when CORS blocks it. |
| `jdownloadsid=` | Id of a jDownloads file, see [jDownloads](jDownloads). |

## Display

| Parameter | Values | Note |
|---|---|---|
| `viewer=` | `pdfjs`, `pdfimage` | Full viewer, or pages as [image](Image-viewer). |
| `style=` | `embed`, `popup`, `new` | In the page, in a popup, or in a new window. |
| `width=` | pixels or percentage | |
| `height=` | pixels | |
| `linktext=` | text | Link text for `popup` and `new`. |
| `showpdfpreview=` | `yes` (default) | Any other value hides the viewer. |
| `filename=` | file name | The viewer is hidden when it does not end in `.pdf`. |

## PDF.js viewer only

| Parameter | Values |
|---|---|
| `page=` | page number |
| `nameddest=` | named destination in the PDF (not a bookmark, untested) |
| `search=` | keywords, highlighted separately |
| `phrase=true` | search the keywords as one phrase |
| `zoom=` | `auto`, `page-actual`, `page-fit`, `page-width`, `page-height` or a percentage such as `150` |
| `pagemode=` | `none` (default), `thumbs`, `bookmarks`, `attachments`, `layers` |

See also [URL parameters and search](URL-parameters-and-search).
