# Image viewer (pdfimage)

`viewer=pdfimage` shows pages of the PDF as images instead of the full PDF.js viewer. It needs the PHP Imagick extension.

```
{pdfviewer viewer=pdfimage jdownloadsid=4 page=1-2,5}
```

## Source

- `jdownloadsid=`: only published files the visitor may see.
- `file=` with a PDF on your own site (*next release, after 1.6.3*). The file is read from disk, so web server access restrictions on it do not apply. Links to other sites do not work.

## Pages

The first page is shown by default. `page=` can be a number, a list or ranges, at most 10 pages (lists, ranges and the buttons: *next release, after 1.6.3*). Wrong input shows page 1. With more than one page there are Previous and Next buttons.

| Parameter | Values | Note |
|---|---|---|
| `navposition=` | `top` (default), `bottom`, `both` | Where the buttons are. |
| `pagenumber=` | `count` (default), `pdfpage` | "Page 2 of 3" or the page number in the PDF. *Next release, after 1.6.3.* |

## Size

- The embedded image keeps the page proportions. `width=` is a maximum; only `height=` in the tag sets a fixed height.
- The image is rendered between 400 and 1240 pixels wide. A percentage or `auto` uses 1000 in the page and 1240 in a popup.
- In a popup the whole page is made to fit.

## Good to know

Images are created with Imagick each time they are requested; the browser caches them for a day. Image URLs are signed with the secret of the site and only work for the file, page and width of the tag. URL parameters such as `?page=` are ignored, so visitors cannot open other pages.
