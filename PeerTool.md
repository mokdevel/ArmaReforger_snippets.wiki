== Peer Tool
* Peer Tool example : https://www.youtube.com/watch?v=YSPg4MAhDfc
* Open World Editor
** Plugins -> Settings -> Peer Tool -> Executable -> {{{C:\Program Files (x86)\Steam\steamapps\common\Arma Reforger\ArmaReforgerSteamDiag.exe}}}
** In Peer Windows below, add to Params {{{-addonDir "C:\YourDir\addons" -debuggerPort 1001}}}
** Under the green play button, select Server locahost + PeerTool
* Peer Tool will search for plugins from addons dir {{{C:\Users\<your username>\Documents\My Games\PeerPlugin1\addons}}} . You can create a symlink to main AR addons folder
** Open CLI as administrator
** Go to PeerPlugin1 folder
** {{{mklink /D addons "C:\Users\<your username>\Documents\My Games\ArmaReforger\addons"}}}
* https://discord.com/channels/105462288051380224/1124747461219590175/1124852708088762518 