# Initial installation and configuration
------------------------------------------------------------------------------------------------------------------------

## Raspberry PI operating system
I'm using Raspbian (stretch compatible) as it have full support for Raspberry PI, simple package manager and it's pretty stable

sudo passwd root (here because I'm lazys, copy pasta ftw)

## Required packages and software
### WXToIMG for ARM

> sudo apt-get install predict python-setuptools ntp cmake libusb-1.0 git sox at nginx

------------------------------------------------------------------------------------------------------------------------

## Install rtl_sdr

vim is not installed by default on rpi "stretch"

`sudo vi /etc/modprobe.d/rtlsdr.conf`

copy:

`blacklist dvb_usb_rtl28xxu`

`blacklist rtl2832`

`blacklist rtl2830`

esc Shift-z-z

------------------------------------------------------------------------------------------------------------------------

clone rlt-sdr git repo:

` cd /tmp/`

` git clone https://github.com/osmocom/rtl-sdr`

` cd rtl-sdr/`

` mkdir build`

` cd build`

` cmake ../ -DINSTALL_UDEV_RULES=ON -DDETACH_KERNEL_DRIVER=ON`

` make`

` sudo make install`

` sudo ldconfig`

` cd /tmp/`

` sudo cp ./rtl-sdr/rtl-sdr.rules /etc/udev/rules.d/`

------------------------------------------------------------------------------------------------------------------------
set ground position in predict; https://gps-coordinates.org/ (need North and west, enter the non decimal version as it is too stupid to accept negatives)

`predict`

`G`

set long and latitude


------------------------------------------------------------------------------------------------------------------------

## Install WXToIMG
There's a deb package for it

> cd ~
> wget https://wxtoimgrestored.xyz/beta/wxtoimg-armhf-2.11.2-beta.deb
> sudo dpkg -i wxtoimg-armhf-2.11.2-beta.deb

`rtl_test`

------------------------------------------------------------------------------------------------------------------------

set ground position in predict; https://gps-coordinates.org/ (need North and west, enter the non decimal version as it is too stupid to accept negatives)

predict

attempting to git clone using your code fails for some reason.

wxtoimg must be run once;

`wxtoimg`

exit, now run

`xwxtoimg`

set ground position in predict; https://gps-coordinates.org/ (need North and east)
mess with xwxtoimg settings. remind users to update and enter product code.

--------------------------------------------------------------------------------------------------------------

`cd ~`

`mkdir weather`

`cd weather`

`mkdir predict`

`cd predict`

cp post.py /home/pi/weather/predict
cp prune.sh /home/pi/weather/predict
cp receive.sh /home/pi/weather/predict
cp schedule.sh /home/pi/weather/predict
cp schedule_sat.sh /home/pi/weather/predict
cp sun.py /home/pi/weather/predict

chmod +x post.py
chmod +x prune.sh
chmod +x receive.sh
chmod +x schedule.sh
chmod +x schedule_sat.sh
chmod +x sun.py

------------------------------------------------------------------------------------------------------------------------
I still have not gotten this part to work properly.
------------------------------------------------------------------------------------------------------------------------

## Raspberry-noaa configuration
Clone this repo
`cd ~`
`git@github.com:reynico/raspberry-noaa.git`
`Move .noaa.conf to your home folder`

`mv raspberry-noaa/.noaa.conf ~/.noaa.conf`
Set your NOAA_HOME and NOAA_OUTPUT paths

Cron the scheduling job
`cat <(crontab -l) <(echo "1 0 * * * /home/pi/raspberry-noaa/schedule.sh") | crontab -`
Set your Twitter credentials
Go to Twitter Developer site and apply for a developer account.
Set your credentials on post.py
`CONSUMER_KEY = ''`
`CONSUMER_SECRET = ''`
`ACCESS_TOKEN_KEY = ''`
`ACCESS_TOKEN_SECRET = ''`
Set Nginx vhost
Copy the nginx.cfg file to `/etc/nginx/conf.d/` folder. Configure your paths then reload nginx

`sudo systemctl reload nginx`