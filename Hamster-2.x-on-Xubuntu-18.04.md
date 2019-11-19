# Installation

**Update 2019-08-31: These instructions are deprecated as of the WAF update(PR #421) in the master branch on 2019-08-25. Since then one can follow the main README instructions.**

Disclaimer: These instructions have (only!) been tested in a freshly installed copy of Xubuntu 18.04. They should work on other recent (>= 2018?) Debian based distributions with default Python 2.7 and default Python3 >= 3.6.

## 1. Download and unzip

Get either the current master branch or a [recent stable release](https://github.com/projecthamster/hamster/releases), for example:

`wget https://github.com/projecthamster/hamster/archive/master.zip`

OR

`wget https://github.com/projecthamster/hamster/archive/v2.2.2.zip`

Unzip and cd into the directory that gets created (eg. `cd hamster-2.2.2`)

## 2. Install prerequisites

`sudo apt-get install gettext intltool python-gconf gconf2 gir1.2-gconf-2.0`

`sudo apt-get install python3-gi-cairo python3-dbus python3-xdg`

## 3. Build and install into system directories

`./waf configure && ./waf clean && ./waf distclean`

`./waf configure build --prefix=/usr`

`sudo ./waf install`

`sudo mv /usr/lib/python2.7/dist-packages/hamster /usr/lib/python3/dist-packages`

Launch the program manually with: `/usr/bin/hamster` to test it.

## 4. Log out and restart your desktop session (gnome, kde, xfce etc.)

Now restart your panels/docks and you should be able to add Hamster!

(For xfce4, I added an empty launcher to the top panel and clicked on "Add new empty item". After starting to type Hamster in the name field, the other fields were found automatically.)

## Notes

1. In order to build and install the help pages, install some additional packages and repeat step 3:
`sudo apt-get install gnome-doc-utils xlstproc docbook-utils yelp`
Hmm, still not working. Oh well. See sources [here](https://github.com/projecthamster/hamster/tree/master/help/C) or a provisional online version [here](https://geraldjansen.github.io/hamster-doc/).

2. Note from @sliwowitz [here](https://github.com/projecthamster/hamster/issues/369#issuecomment-493931955):
   > On Ubuntu 19.04, there is no python-gconf (or python3-gconf) package in the repos anymore. I was able to run hamster with this combination:

    `sudo apt-get install gettext intltool gconf2 gir1.2-gconf-2.0 python3-gi-cairo python3-dbus python3-xdg`

3. Note from @pwhipp [here](https://github.com/projecthamster/hamster/issues/356#issuecomment-509799293):
   > ... when you do the configure step make sure that everything is found. You may also need glib-genmarshal, 
      libglib2.0-dev, libdbus-glib-1-dev, docbook-utils, gnome-doc-utils, xsltproc.