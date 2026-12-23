# jDownloads

Show file 4 in an article:

```
{pdfviewer jdownloadsid=4}
```

In the *downloads* and *download details* layouts:

```
{pdfviewer jdownloadsid={file_id} filename="{file_name}"}
```

`filename` is needed to check that the file is a PDF.

## Custom fields

jDownloads custom fields can fill a parameter. They only work when the code is placed in a jDownloads layout (*downloads* or *download details*) used for your downloads:

```
{pdfviewer jdownloadsid={file_id} filename="{file_name}" page={jdfield 4}}
{pdfviewer jdownloadsid={file_id} filename="{file_name}" search={jdfield 5}}
{pdfviewer jdownloadsid={file_id} filename="{file_name}" showpdfpreview={jdfield 3}}
```

With `showpdfpreview` a checkbox or dropdown field that returns `Yes` decides per file whether the viewer is shown.

In articles you can use Joomla article fields (set *Show label* to hide):

```
{pdfviewer jdownloadsid=4 page={field 2}}
```

jDownloads custom fields cannot be used in articles.
