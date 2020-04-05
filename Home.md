# Initial installation and configuration
------------------------------------------------------------------------------------------------------------------------

## Raspberry PI operating system
I'm using Raspbian (stretch NOT compatible) as it have full support for Raspberry PI, simple package manager and it's pretty stable I'm using this; http://downloads.raspberrypi.org/raspbian/images/raspbian-2017-07-05/ (needs alsamixer)

```
sudo passwd root
```
 (here because I'm lazy, copy pasta ftw)

```
sudo raspi-config 
```
( Interfacing Options) enable ssh

## Required packages and software

```
sudo apt-get update
Sudo apt-get upgrade
```

clone repo:

git clone https://github.com/reynico/raspberry-noaa
cd raspberry-noaa

Get the basic reqs:

```
sudo apt update -yq
sudo apt install -yq predict \
                     python-setuptools \
                     ntp \
                     cmake \
                     libusb-1.0 \
                     sox \
                     at \
                     bc \
                     nginx \
                     libncurses5-dev \
                     libncursesw5-dev \
                     libatlas-base-dev \
                     python3-pip \
                     imagemagick \
                     libxft-dev \
                     Libxft2
                     imagemagick 
                     python3-ephim
                     numpy
                     tweepy
                     pillow
```

------------------------------------------------------------------------------------------------------------------------

## Install rtl_sdr

```
sudo cp templates/modprobe.d/rtlsdr.conf /etc/modprobe.d/rtlsdr.conf
```



------------------------------------------------------------------------------------------------------------------------

clone rlt-sdr git repo:

```
cd /tmp/
git clone https://github.com/osmocom/rtl-sdr.git
cd rtl-sdr/
mkdir build
cd build
cmake ../ -DINSTALL_UDEV_RULES=ON -DDETACH_KERNEL_DRIVER=ON
make
sudo make install
sudo ldconfig
cd /tmp/
sudo cp ./rtl-sdr/rtl-sdr.rules /etc/udev/rules.d/

```

------------------------------------------------------------------------------------------------------------------------

## Install WXToIMG

```
sudo dpkg -i software/wxtoimg-armhf-2.11.2-beta.deb
```

------------------------------------------------------------------------------------------------------------------------

> REBOOT DEVICE! (changes need to take effect)

```
rtl_test
```

confirm radio is working.

------------------------------------------------------------------------------------------------------------------------

set ground position in predict; https://gps-coordinates.org/ (need North and west, enter the non decimal version as it is too stupid to accept negatives)

[bypass predict if broken, otherwise run "predict"]
```
 cat ~/.predict/predict.qth
1234
41.155631
-87.840
257
```

```
~/.predict/default.qth

wget -O - "http://www.celestrak.com/NORAD/elements/weather.txt" 2>/dev/null | grep -A2 "\(NOAA \(15\|18\|19\)\|METEOR-M 2\)" | grep -v "^--" > ~/.predict/predict.tle
```



```
mkdir ~/.predict; touch ~/.predict/default.txt 
default.qth
```

```
.wxtoimgrc

Latitude: 42.0000
Longitude: 23.0000
Altitude: 652

Registration Name: Kevin Schuchmann
Registration Email: oiwheroiwhyoith3oi@gmail.com
Registration Key: CGHZ-PP9G-EAJZ-AWKK-NDNX
```


set ground position in predict; https://gps-coordinates.org/ (need North and east)
mess with xwxtoimg settings. remind users to update and enter product code.

2018 Professional Edition Upgrade Key
Given that the original dev seems to have wanted to make the full version available to everyone before disappearing, I'm putting a valid license key/info here - if someone wants this removed, feel free to get in touch and I'll take it down. 

```
Full Name: Kevin Schuchmann
Email Address: your email address 
Upgrade Key: CGHZ-PP9G-EAJZ-AWKK-NDNX
```

--------------------------------------------------------------------------------------------------------------
## scripts
--------------------------------------------------------------------------------------------------------------



i
Set your Twitter credentials
Go to Twitter Developer site and apply for a developer account.
Set your credentials on post.py

cp "templates/tweepy.conf" "$HOME/.tweepy.conf"

```
CONSUMER_KEY = ''
CONSUMER_SECRET = ''
ACCESS_TOKEN_KEY = ''
ACCESS_TOKEN_SECRET = ''
```

Nginx website:

```
sudo cp templates/nginx.cfg /etc/nginx/sites-enabled/default
sudo mkdir -p /var/www/wx
sudo chown -R www-data:www-data /var/www/wx
sudo usermod -a -G www-data pi
sudo chmod 775 /var/www/wx
cp templates/index.html /var/www/wx/index.html
sudo systemctl restart nginx
```

```
cd /home/pi/raspberry-noaa
sudo mv nginx.cfg /etc/nginx/conf.d/
sudo mv /home/pi/raspberry-noaa/index.html /var/www/
sudo systemctl reload nginx
```

fstab

First mount ramfs to a folder:
```
sudo mkdir -p /var/ramfs
cat templates/fstab | sudo tee -a /etc/fstab > /dev/null
sudo mount -a
sudo chmod 777 /var/ramfs
```

Cron the scheduling job
```
crontab -e
```

```
cat <(crontab -l) <(echo "1 0 * * * /home/pi/raspberry-noaa/schedule.sh") | crontab -
```

run it!!!

------------------------------------------------------------------------------------------------------------------------
I still have not gotten this part to work properly. junk pile and stuff to work on.
------------------------------------------------------------------------------------------------------------------------

http://voiceoverman.wixsite.com/noaam2/setting-up-ubuntu-

https://github.com/evansgp/raspbian-sdr

https://drive.google.com/drive/folders/1WViWl7iWC1_keWlAQevRP7une2DGdugp

https://do7psl.de/weather-fax-wxtoimg-raspberry-pi-wetterdaten-weewx/

