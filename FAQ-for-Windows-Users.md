## Installation

### The easy way

Please check the [.appveyor.yml][] file on this project to see an example of how to setup a Windows environment for this tool.

### Manually

Download and install Tesseract from here:
https://digi.bib.uni-mannheim.de/tesseract/tesseract-ocr-setup-3.05.01.exe

If you intend to use additional languages, make sure to select the corresponding language packages during the installation process:
[![Additional languages on Tesseract Installation][additional_langs]][additional_langs]

## Note

For some reason, on Windows you need to pass the **absolute** path of the image.
[![Running Tesseract PHP script on Windows][running_script]][running_script]

[.appveyor.yml]:https://github.com/thiagoalessio/tesseract-ocr-for-php/blob/master/.appveyor.yml
[additional_langs]:https://thiagoalessio.ams3.digitaloceanspaces.com/tesseract-additional-lang-installation.png
[running_script]:https://thiagoalessio.ams3.digitaloceanspaces.com/running-tesseract-script-on-windows.png