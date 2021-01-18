# Welcome to the WebWatch wiki!
DESCRIPTION: This tool is used for checking the SAP Web Dispatcher status and Stop/Start it based on the Java engine status to match Azure LB load distribution.


## Features: --->
* 01: WebWatch will keep monitoring the webdispatcher of the SAP system every 10 minutes.
* 02: If the WebWatch finds out that the Java Server & SAP applications are running & webdispatcher is down, it will restart the webdispatcher & notify.
* 02: If the WebWatch finds out that the Java Server & SAP applications are down & webdispatcher is running, it will shutdown the webdispatcher & notify.
* 02: If the WebWatch finds out that the Java Server & SAP applications are running & webdispatcher is also running, it will just chill & wait for its next run after 10 minutes.


## Below is the right way to execute this tool: --->
 Please execute me as the webadm user only.
*  Adhoc execution --> ./WebWatch SID WEB 90 00
*  Cron execution -->
Script to check the SAP Web Dispatcher status and start if it is down, kill it if Java or SLS services are down       
00,10,20,30,40,50 * * * * /Filesystem/WebWatch SID WEB 90 00 > /dev/null 2>&

