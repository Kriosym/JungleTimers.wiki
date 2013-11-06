Click [here](https://dl.dropboxusercontent.com/u/43201238/Update_Downloader.exe) to download the Latest Binary installer for Jungle Timers.

Click [here] (https://github.com/Kriosym/JungleTimers/commits?author=Kriosym) for version history/commits.

Greetings Summoners!

Jungle Timers by Kriosym is a Server/Client (or standalone) Application to time jungle respawns in 5v5 Summoners Rift. 

After launch, simply click the "Server GO!" button to launch to Server component, then have all Team Mates (including yourself) input your IP Address or Domain and press Connect.

Timers can be started or stopped via button click or hotkeys (Buttons are NUMPAD 1 through 6 by default, user configurable from right-click > options dialog).

As any team mate triggers a timer activation or cancellation, all clients countdown for that MOB will synchronize, which can be pretty useful seeing as how a given team mate may witness the death of a jungle mob and want to keep everybody informed, whilst other team mates are often engrossed in CS or fighting and may not notice.

Sounds will play when the timers are activated (mob dies), deactivated (timer ends or manually cancelled by a team mate early), and at a configurable warning interval (20 seconds prior to respawn by default). All sounds and warning timer notification are user configurable through right click > options dialog.

Some tips - 
* Hotkeys are numpad 1-6 by default, but are user definable.
* The ServerApplication is listening on Port 11000 which will need to be port-forwarded in the router/firewall/model of whichever Player chooses to be host.
* To get to options, right-click anywhere on blank area of form.
* You can toggle the annoying opening music off by clicking the speaker icon at top-right, this preference is remembered (it wont play again at next launch).

Known Bugs - 
* v1.6a and below may not launch the updater as expected. Users of versions below this should re-download v1.6b or higher (Latest Release Binary Installer is always [here](https://dl.dropboxusercontent.com/u/43201238/Update_Downloader.exe)).
* Some networks may not be able to access the host, as port 11000 is nonstandard. A user-configurable port option is coming soon.
* Hotkey definitions in options menu are auto-populated from generic dictionary. There are duplicate keys as well as invalid keys listed. Use trial and error to see what works for your PC. This will need to be cleaned up at some point but is kind of low on my priority list at the moment (Read: ITS BORING TO FIX!)

I've got loads of ideas for this app still, but I'm still a novice programmer, so it will take some time.

Things I've already got working in test bed which will be coming soon include - 
* In Game Overlays for the timers (even in full screen mode) for those without dual monitor setups.
* Change timer format from SECONDS to MM:SS.
* Instant Skype Call Host generation and instant client call join via Skype URI's, user configurable (disable-able) of course.
* LOLKing stat display on client list for team mates (good for pug groups) as well as enemy team (Enemy Player Names will need to be manually entered).
* In App Help Wizard.