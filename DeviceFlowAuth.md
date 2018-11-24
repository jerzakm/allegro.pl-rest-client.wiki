# Device flow for apps

Wrapper for new device flow introduced on 14.11.2018 for apps without GUI etc.

More here: https://developer.allegro.pl/auth/#DeviceFlow


### 1. Initialize class for your app and user who will log into it

After successful authentication UserAuth class will be used to execute any queries on behalf of that user, it should be stored securely somewhere.

  
    UserAuth userAuth = new UserAuth();
    
    AllegroApp allegroApp = new AllegroApp()                    
                    .setClientID("YOUR_CLIENT_ID")
                    .setClientSecret("YOUR_CLIENT_SECRET")
                    .setAppName("APP_NAME") //not required
                    .setAppType(AppType.DEVICE); //not required

### 2. Register device

This returns a URL that Allegro user has to click in order to authorize your app to use their account.

Provide it with AllegroApp from earlier and HttpClient
            
                        
            AuthDeviceFlow authDeviceFlow = new AuthDeviceFlow(allegroApp, httpClient)
                    .registerDevice(userAuth);

Then you can use **getUserVerificationURI()** to get the link user has to follow to authorize the app. 

            
            System.out.println(authDeviceFlow.getUserVerificationURI());
            
            
It looks like this: https://allegro.pl/skojarz-aplikacje?code=0bqd7dpuy

### 3. Listen for user authentication

Now we're waiting for user to authorize our app on allegro.pl and have to send requests to find out if they did it.


AuthDeviceFlow **listenForUserAuth()** sends requests to check if user authenticated, returns UserAuth (empty when not authenticated and containing data after authentication) 

AuthDeviceFlow **isAuthenticated()** lets you know when to stop listening

It can be put in a simple while loop or some sort of scheduling:

        while(!authDeviceFlow.isAuthenticated()) {
                        userAuth = authDeviceFlow.listenForUserAuth();
                    }
                    
UserAuth contains access and refresh tokens and should be saved securely for future use.                           
                    
### 4. Refreshing user token

User token has to be refreshed periodically, you can find out when it expires with:
            
        int secondsTillExpired = userAuth.getExpiresIn();                  
                
Refresh with:                
        
        UserAuth userAuth = new AuthDeviceFlow(allegroApp,httpClient)
                .refreshUserAuth(userAuth);
                
It returns UserAuth with new access and refresh tokens that should be saved for the next time you need to refresh auth.