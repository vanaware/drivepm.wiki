Here are basic instructions on how to use DrivEPM

# OAUTH2 Authorization

1. Go to [Google Developer Console](https://console.developers.google.com) to create an Project  
    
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

# Create Google Drive Sheet

4. Create an drive sheet and write down the created sheet ID    
    
	[[images/google_newsheet.png]]    
	
	[[images/google_sheetID.png]]    
	
	In my case this was :    
	> SheetID = 16NkAiBXX-x6UTBBtiwsA8i8caUz3crak6eSBpgALmWE      
	
# Create DrivEPM config file

5. Create a configuration file named "drivEPM.config" and put it on the same folder of your project ".mpp" file with these contents:    
    
	> "SheetID","16NkAiBXX-x6UTBBtiwsA8i8caUz3crak6eSBpgALmWE"    
    > "ClientID","630494151739-kfrm8clt01h0jchbs6ld23t07etreiaj.apps.googleusercontent.com"    
    > "ClientSecret","JDZmX5WYEuGCuZ0APvT5X6QA"    
	
	These information above are just an example, you must use your own data.    
	
# Setup VBA references, modules and classes

6. Open project file with macros enabled and at VBA for application references add these:   
    * Microsoft Internet Controls and
	* Microsoft XML    
    
7. Add classes:   
    * cBrowser, 
	* cJobject, 
	* cOauth2, 
	* cProject, 
	* cSheetsV4 and 
	* cStringChunker    
    
8. Add modules:   
    * functions and
	* drivEPM    
    
# OAUTH2 Final Setup

9. Before first use you must execute VBA macro "RunOnce()"     

	[[images/google_oauthstep.png]]    