# Guide: editor button

The editor button writes the `{pdfviewer}` line for you. [Install](Installation) the extension first.

## 1. Set up the button

Go to **System > Manage > Plugins** and check that **Button - pdfviewer** is enabled. The window uses the [settings of the content plugin](Content-plugin) as its defaults.

The button has one setting of its own, **Save default values in the tag**:

- **No** (standard): the `{pdfviewer}` line only contains what differs from the content plugin. If you change the content plugin settings later, existing articles change with them.
- **Yes**: the line also contains the current settings that apply to your choice: viewer, display style, width and height, link text, and for more than one `pdfimage` page the image navigation and page number. The article keeps looking the same when the content plugin settings change. Lines you inserted earlier are not changed.

## 2. Open the window

Open an article, place the cursor where the PDF should appear, and choose **PDF viewer** in the editor's button menu.

## 3. Pick the file

- **jDownloads file**: choose it from the list. Type in the search field to find it by title, category or file name.
- **PDF link**: type the address, such as `/images/file.pdf` or `https://...`.

## 4. Choose how it is shown

- **Viewer**: `pdfjs` (full reader) or `pdfimage` (pages as pictures, only for files on your own site or in jDownloads; a link to another site cannot be shown this way).
- **default (...)** means: what is set in the content plugin. With **Save default values in the tag** that value is written in the line.
- **Display style**: embed, popup or new window.
- **Width** and **Height**: leave empty to use the default.
- **Link text**: for popup and new window. A jDownloads file fills in its title.

## 5. Choose where it opens

The window only shows the options that fit your choice.

With `pdfjs`:

- **Search**: words to highlight, with **Search as one phrase** if they belong together.
- **Page number**: the page to start on. It is hidden when you search.
- **Page zoom** and **Sidebar** (for example bookmarks).

![The window with the pdfjs options](https://raw.githubusercontent.com/Tazzios/pdfviewer/main/documentation/editor-dialog-pdfjs.png)

With `pdfimage`:

- **Page number**: one page, or several such as `1-2,5` (at most 10).
- With more than one page: **Image navigation** (where the buttons are) and **Image page number**.

![The window with the pdfimage options](https://raw.githubusercontent.com/Tazzios/pdfviewer/main/documentation/editor-dialog-pdfimage.png)

## 6. Insert

Check the line shown at the bottom and click **Insert**. Save the article and view it.

To change a PDF later, edit the line in the article or remove it and use the button again.
