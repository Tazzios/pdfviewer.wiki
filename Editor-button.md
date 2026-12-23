# Guide: editor button

The editor button writes the `{pdfviewer}` line for you. Install the package first, see [Installation](Installation).

## 1. Set up the button

Go to **System > Manage > Plugins**, open **Button - pdfviewer** and enable it. Here you choose what is preselected in the window: viewer, style and sizes.

![Settings of the button plugin](https://raw.githubusercontent.com/Tazzios/pdfviewer/main/documentation/button-settings.png)

## 2. Open the window

Open an article, place the cursor where the PDF should appear, and choose **PDF viewer** in the editor's button menu.

![PDF viewer in the button menu of the editor](https://raw.githubusercontent.com/Tazzios/pdfviewer/main/documentation/editor-button-menu.png)

## 3. Pick the file

- **jDownloads file**: choose it from the list.
- **PDF link**: type the address, such as `/images/file.pdf` or `https://...`.

## 4. Choose how it is shown

- **Viewer**: `pdfjs` (full reader) or `pdfimage` (pages as pictures, only for files on your own site or in jDownloads).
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

- **Page number**: one page or several, such as `1-2,5`.
- With more than one page: **Image navigation** (where the buttons are) and **Image page number** (*next release, after 1.6.3*).

![The window with the pdfimage options](https://raw.githubusercontent.com/Tazzios/pdfviewer/main/documentation/editor-dialog-pdfimage.png)

## 6. Insert

Check the line shown at the bottom and click **Insert**. Save the article and view it.

To change a PDF later, edit the line in the article or remove it and use the button again.
