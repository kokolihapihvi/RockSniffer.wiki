## To get the Rocksniffer working as an overlay on your stream
1a. Download the lastest version of the [RockSniffer.](https://github.com/kokolihapihvi/RockSniffer/releases)
1b. The project has been converted to .NET 6, you may need to install the .NET 6 runtime to be able to run it
You can download the runtime here: https://dotnet.microsoft.com/download/dotnet/6.0/runtime
2. Extract the .zip file into a Rocksniffer folder.
3. Once extracted, open up the new Rocksniffer folder you have created > addons > current song.
4. In the current song folder, double click the html file named 'current_song'.
5. Copy the url and paste into a browser source in OBS or StreamLabs OBS.
6. Repeat step 5 for the other addons available at your discression, they arent mandatory.
7. Return back to the main Rocksniffer folder.
8. Open up the config folder and then open the addons file and make sure "enableAddons" = true.

If you made it this far the Rocksniffer should work for you. 
Open up the Rocksniffer.exe file and then Rocksmith 2014: Remastered, the current song overlay should appear in OBS when you start playing a song in Learn A Song mode.
