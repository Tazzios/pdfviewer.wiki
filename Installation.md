# Installation

## Requirements

- Joomla 5 or 6
- PHP Imagick extension, only for the [image viewer](Image-viewer)
- jDownloads, only when you use `jdownloadsid=`

## Install

PDFviewer is one package with both the content plugin and the editor button. It is listed in the [Joomla Extensions Directory](https://extensions.joomla.org/), so you can install it from your backend.

1. Go to **System > Install > Extensions** and open the tab **Install from Web**.
2. Search for **pdfviewer**, open it and click **Install**.

   ![PDFviewer in Install from Web](https://raw.githubusercontent.com/Tazzios/pdfviewer/main/documentation/install-from-web.png)
3. Go to **System > Manage > Plugins** and check that **Content - pdfviewer** and **Button - pdfviewer** are enabled.

You can also download `pkg_pdfviewer_<version>.zip` from the [releases](https://github.com/Tazzios/pdfviewer/releases) and upload it in **System > Install > Extensions**.

## Update

Joomla offers updates in System > Update > Extensions. The Changelog button there shows what changed. Sites with only one of the old separate plugins get the package, which installs both.
