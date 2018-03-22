# phpSysInfo documentation

## Installation

* [Download latest release](https://github.com/stevecharon/phpsysinfo/releases)
* or track master branch with git: `git -b stable clone git@github.com:stevecharon/phpsysinfo.git`

* Copy phpsysinfo.ini.new to phpsysinfo.ini
* Adjust phpsysinfo.ini to your needs
* Open the page in a web browser!

## Docker

* `sudo docker build -t phpsysinfo github.com/stevecharon/phpsysinfo`
* `sudo docker run -i -p 8080:80 -t phpsysinfo`
* go to [http://localhost:8080/phpsysinfo/](http://localhost:8080/phpsysinfo/)

## Build


* master [![Build Status](https://secure.travis-ci.org/stevecharon/phpsysinfo.png?branch=master)](https://travis-ci.org/stevecharon/phpsysinfo)