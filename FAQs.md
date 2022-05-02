## What's meterN requirements ?
It just need a web server and PHP, no databases are needed. The calendar and curl extensions have to be enable in php.

## Will meterN work with Windows ?
Not right now. The code will certainly need some minors tweaks to make it work. Contact me if you plan to run meterN on this platform.

## Is it open-source ?
meterN is released under the GNU GPLv3 license (General Public License)

## So, it's free ?
Yes but Highcharts, the javascript charting library bundled in this package is free for non-commercial use only.

## What is the format meterN understand ?
Check the 'How-to' page. And if you make an com.app for meterN, share your code =)

## How to update ?
Use the updater and follow the procedure. You may also : Stop meterN, remove everything but keep a copy of "data" & "config" directories. Extract the latest archive on your web server's folder. (tar -xzvf metern*.tar.gz) Import your previous "data" & "config" directories. Then, go into the administration.<br>
eg : Stop mN then<br>
`cd /var/www/`<br>
`sudo mkdir metern_backup`<br>
`sudo mv /var/www/metern/ /var/www/metern_backup/`<br>
`sudo wget https://github.com/jeanmarc77/meterN/releases/download/1.2.3.2/metern1.2.3.2.tar.gz`<br>
`sudo tar -xzvf metern1.2.3.2.tar.gz`<br>
`sudo rm metern1.2.3.2.tar.gz`<br>
`sudo cp -rp /var/www/metern_backup/data /var/www/metern/data`<br>
`sudo cp -rp /var/www/metern_backup/config /var/www/metern/config`<br>
`sudo chown -R www-data:www-data /var/www/metern/`<br>

## Can i assign a meter number to another one?
You can decommission a meter, it allow to reassign a meter to another one.
The detailled data of the last 2 days will be backuped and data will be removed in currently use csv for this meter.

## Did i plan to use a database like MySQL or SQLlite ?
No, or at least not in a short future (months,years..). But, if it ever need more complicated statistics, i could consider a dB approach.

## Is it multilingual ?
Yes.

## Can meterN send warning messages?
Yes, it monitor your consumption/production and it will send you an email.
You can also use the Pushover or Telegram service to received instant notification on your mobile.

## Can i submit code or participate to the project ?
Sure, the code and the UI should respect the principle : Simple while powerfull.
That mean simple to admin and to use, light-weight, fast, clean UI, less is more, etc..