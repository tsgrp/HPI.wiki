## Moving to alfresco docs

In order to have OpenOverlay apply the expected fonts to overlays/watermarks, the Truetype Arial font is expected to be installed on the server that runs OpenContent. Arial is typically installed on Windows servers by default. Here are some instructions for other operating systems below:

### Ubuntu

`sudo apt install ttf-mscorefonts-installer`

### CentOS

1. Place fonts into the `/usr/share/fonts` directory
1. Run `fc-cache -v /usr/share/fonts/ && fc-cache-64 -v /usr/share/fonts/`