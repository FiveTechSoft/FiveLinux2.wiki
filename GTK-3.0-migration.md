wsl --install -d openSUSE-Leap-15.5

sudo zypper refresh

sudo zypper update

sudo zypper install pango pango-tools fontconfig

sudo zypper install dejavu-fonts liberation-fonts

sudo zypper install gcc git mc make

sudo zypper remove gtk2

sudo zypper install gtk3-devel pkg-config

pkg-config --modversion gtk+-3.0

sudo zypper install libglade2-devel

git clone https://github.com/harbour/core harbour

https://get.opensuse.org/leap/15.6/#download and virtualbox