# Guide: content plugin

The content plugin shows the PDF on your page. [Install](Installation) it first. You add PDFs with the [editor button](Editor-button); here you set how they look.

## 1. Choose your defaults

Go to **System > Manage > Plugins** and open **Content - pdfviewer**. You can leave everything as it is, or change:

- **Default viewer**: `pdfjs` is a full PDF reader. `pdfimage` shows pages as pictures and needs the PHP Imagick extension on your server.
- **Default viewer style**: Embedded, Modal Popup or Open in new window.
- **Default linktext**: the text of the link for a popup or new window.
- **Embed and popup size**: width and height.
- **Image navigation**: where the Previous and Next buttons of the picture viewer are.

## 2. Pages as pictures

With `pdfimage` you show only some pages, for example a cover or a price list. Without a page number you see page 1; you can show at most 10 pages. With more than one page, visitors get Previous and Next buttons. The PDF must be on your own site or in jDownloads. Showing your own file this way (not jDownloads) comes in the *next release, after 1.6.3*.

## 3. jDownloads previews

To show a preview for every PDF in jDownloads, put this line in the *downloads* or *download details* layout:

```
{pdfviewer jdownloadsid={file_id} filename="{file_name}"}
```

See [jDownloads](jDownloads) for custom fields.

### Make PDFs findable

Joomla Smart Search does not read inside a PDF. Create a text field for the article or download and paste the text of the PDF into it. Visitors can then find it, and the viewer highlights their search word.

## Something not working?

- **The line `{pdfviewer ...}` stays visible as text**: the content plugin is not enabled.
- **The old page number keeps showing**: reload with Ctrl+F5.
- **A PDF from another website stays empty**: that website blocks it. Upload the file to your own site.
- **Need more help**: turn on **DEBUG output** in the plugin settings.

Next: [Editor button](Editor-button). All options are listed in [Tags and parameters](Tags-and-parameters).
