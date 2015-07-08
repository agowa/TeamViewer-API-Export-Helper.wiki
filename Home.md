FAQ:

* How to work around these Line wraps in the description field?
 - Open the file in Notepad++ and go to "Search" => "Replace..." => Check "Advanced (\n, \r, \t, \0, \x...)" => Write "\r\n" into the "Search for" Line and one white space into "Replace with" => Finally hit "Replace all" and save the file.
* Is there a command line switch for silent run?
 - Simply run "TeamViewer-API-Export-Helper.exe /?" and it will show up
 - As of now the Syntax is: /token \<TeamViewer-User-Token\> /run /save \<Save-Directory\>
 - The GUI will show you the current state.
* How can I use the command line switches?
 - Write a simple batch with a goto loop and a timeout 3600 or so to get a export every 3600 seconds.
* How well tested is the software?
 - It was tested with the help of a company with round about 1000 Clients and it worked smoothly.
* Where to get the Token?
  - Go to TeamViewer.com and select "Web Login" in the upper right corner
  - Login
  - Click on your profile name and select "Edit profile"
  - Click on Apps and Create a new Script token with read access to one or all of the following: "User-Management"; "Group Management"; "Computers & Contacts"
* If I want to create a token with read access to "Computers & Contacts", I receive an error, that it is not supported.
  - Check your license, a TeamViewer 10 License is required.
  - If you still get this error, you can share the groups with a newly created account (not associated with your actual account) and create a token from there, but verify your TeamViewer license first. 