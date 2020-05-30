Install dependencies
`sudo apt install -y cmake meson libgtk-3-dev libgirepository1.0-dev libnotify-dev libgail-3-dev libxml2-dev libxapp-dev libexif-dev libexempi-dev libcinnamon-desktop-dev intltool`

Call meson
`meson builddir`

Compile app
`cd builddir`
`sudo ninja && sudo ninja install`

Run nemo
`nemo`
`nemo-desktop`
