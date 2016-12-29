Here are basic instructions on how to setup DrivEPM

1. <a href="#oauth2">OAUTH2 Authorization</a>
2. <a href="#sheet">Create Google Drive Sheet</a>
3. <a href="#config">Create DrivEPM config file</a>
4. <a href="#vba">Setup VBA references, modules and classes</a>
5. <a href="#runonce">OAUTH2 Final Setup</a>

<a name="oauth2" />
# OAUTH2 Authorization

1. Go to [Google Developer Console](https://console.developers.google.com) to create an Cloud Project  
    
	[[images/google_project.png]]    
	
2. Enable Sheets API    
    
	[[images/google_sheetsAPI.png]]    

3. Create a OAUTH client ID    
    
	[[images/google_client_ID.png]]    
	
	* Choose a name for this ID    
	
	[[images/google_client_name.png]]    
	
	* Copy the client ID and client secret bellow    
	
	[[images/google_client_secret.png]]     
	
	In my case this was :    
	> ClientID = 630494151739-kfrm8clt01h0jchbs6ld23t07etreiaj.apps.googleusercontent.com   
	> ClientSecret = JDZmX5WYEuGCuZ0APvT5X6QA     

<a name="sheet" />
# Create Google Drive Sheet

1. Create an drive sheet and write down the created sheet ID    
    
	[[images/google_newsheet.png]]    
	
	[[images/google_sheetID.png]]    
	
	In my case this was :    
	> SheetID = 16NkAiBXX-x6UTBBtiwsA8i8caUz3crak6eSBpgALmWE      
	
<a name="config" />
# Create DrivEPM config file

1. Create a configuration file named "drivEPM.config" and put it on the same folder of your project ".mpp" file with these contents:    
    
	> "SheetID","16NkAiBXX-x6UTBBtiwsA8i8caUz3crak6eSBpgALmWE"    
    > "ClientID","630494151739-kfrm8clt01h0jchbs6ld23t07etreiaj.apps.googleusercontent.com"    
    > "ClientSecret","JDZmX5WYEuGCuZ0APvT5X6QA"    
	
	These information above are just an example, you must use your own data.    
	
<a name="vba" />
# Setup VBA references, modules and classes

1. Open project file with macros enabled and at VBA for application references add these:   
    * Microsoft Internet Controls and
	* Microsoft XML    
    
2. Add classes:   
    * cBrowser, 
	* cJobject, 
	* cOauth2, 
	* cProject, 
	* cSheetsV4 and 
	* cStringChunker    
    
3. Add modules:   
    * functions and
	* drivEPM    

<a name="runonce" />    
# OAUTH2 Final Setup

9. Before first use you must execute VBA macro "RunOnce()"     

	[[images/google_oauthstep.png]]    
	
	This VBA code will save OAUTH Authorization token into windows registry, so after first run and for security reasons you may remove these OAUTH ID and secret lines from "drivEPM.config".   
	
	"drivEPM.config" will just look like this:    
    
	> "SheetID","16NkAiBXX-x6UTBBtiwsA8i8caUz3crak6eSBpgALmWE"   
	
