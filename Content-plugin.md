# Guide: content plugin

The content plugin turns a line of text such as `{pdfviewer file=/images/file.pdf}` into a PDF viewer on your page. This guide takes you through it from start to finish.

Install the package first, see [Installation](Installation).

## 1. Choose your defaults

Open the plugin **Content - pdfviewer**. You can leave everything as it is, or change:

- **Default viewer**: `pdfjs` is a full PDF reader. `pdfimage` shows pages as pictures and needs the PHP Imagick extension on your server.
- **Default viewer style**: Embedded, Modal Popup or Open in new window.
- **Default linktext**: the text of the link for a popup or new window.
- **Embed and popup size**: width and height.

The [editor button](Editor-button) uses these settings too (*next release, after 1.6.3*).

![Settings of the content plugin](https://raw.githubusercontent.com/Tazzios/pdfviewer/main/documentation/content-settings.png)

## 2. Choose how it looks

Add words to the line to change one PDF only.

In a popup, with your own link text:

```
{pdfviewer file=/images/file.pdf style=popup linktext="Read the manual"}
```

![PDF opened in a popup](https://raw.githubusercontent.com/Tazzios/pdfviewer/main/documentation/result-popup.png)

In a new window:

```
{pdfviewer file=/images/file.pdf style=new}
```

A different size:

```
{pdfviewer file=/images/file.pdf width=80% height=600}
```

## 3. Open at the right place

| To | Add |
|---|---|
| Start on page 3 | `page=3` |
| Highlight words | `search="garden house"` |
| Highlight them as one phrase | `search="garden house" phrase=true` |
| Fit the page to the width | `zoom=page-width` |
| Show the bookmarks next to the page | `pagemode=bookmarks` |

When you use `search=`, the viewer goes to the found words instead of the page number.

![Embedded PDF with a highlighted search word](https://raw.githubusercontent.com/Tazzios/pdfviewer/main/documentation/result-embed.png)

## 4. Show pages as pictures

Use `viewer=pdfimage` to show only some pages, for example a cover or a price list:

```
{pdfviewer file=/images/file.pdf viewer=pdfimage page=1-2,5}
```

- Without `page=` you see page 1. Showing more pages, at most 10, comes in the *next release, after 1.6.3*.
- With more than one page, visitors get Previous and Next buttons. Move them with `navposition=top`, `bottom` or `both`.
- The number between the buttons counts the shown pages ("Page 2 of 3"). With `pagenumber=pdfpage` it is the page number in the PDF. *Next release, after 1.6.3.*
- The PDF must be on your own site or in jDownloads. Showing `file=` this way comes in the *next release, after 1.6.3*.

![Pages shown as pictures with Previous and Next buttons](https://raw.githubusercontent.com/Tazzios/pdfviewer/main/documentation/result-pdfimage.png)

## 5. Use jDownloads

Use the number of the download instead of `file=`:

```
{pdfviewer jdownloadsid=4}
```

To show a preview for every PDF in jDownloads, put this in the *downloads* or *download details* layout:

```
{pdfviewer jdownloadsid={file_id} filename="{file_name}"}
```

See [jDownloads](jDownloads) for custom fields.

### Make PDFs findable

Joomla Smart Search does not read inside a PDF. Create a text field for the article or download and paste the text of the PDF into it. Visitors can then find it, and the viewer highlights their search word.

## Something not working?

- **The line stays visible as text**: the plugin is not enabled.
- **The old page number keeps showing**: reload with Ctrl+F5.
- **A PDF from another website stays empty**: that website blocks it. Upload the file to your own site.
- **Need more help**: turn on **DEBUG output** in the plugin settings.

Next: [Editor button](Editor-button). All options are listed in [Tags and parameters](Tags-and-parameters).
