Welcome to the smart-home-nodejs wiki!

Some voice commands:
- exec: Increase reading lamp brightness
- query: what is the brightness of table lamp

references:
- https://developers.google.com/actions/smarthome/
- http://techdiy.tk/2018/05/08/Google%20Assistant%20Smart%20Home%20%E7%B0%A1%E4%BB%8B/

Summary of Flow (please check [detailed readme](https://github.com/grimmer0125/smart-home-nodejs) in the meanwhile):
1. https://console.actions.google.com/
 create a project for actions: e.g. SmartHomeTest. Then choose Home Control 
2. https://console.cloud.google.com/, enable Graph API, choose the same project, get API key to replace the key in `config-provider.js`, this key is for `REQUEST_SYNC`. Without this, users will not see the new & added devices. 
3. [For device state push] https://console.cloud.google.com/apis/credentials, create a service account for the same project, replace jwt-key.json
4. `npm install` (prerequisite)
5. `npm start, get the site url (like `https://xxxx.ngrok.io/`), use the pre-filled account to login
6. add virtual device(s) on this website (this step can be done later)
7. login in https://console.actions.google.com/, choose your project, edit
    1. invocation (whose name is used to be searched in your phone's google assistant)
    2. edit action (its fulfillment URL is like `https://xxxx.ngrok.io/smarthome`) 
    3. account linking:
        1. fill (OAuth) client ID & client secret (which is hard-coded in `config-provider.js`). The console log also includes this information. 
        2. Authorization URL, Token URL), https://xxxx.ngrok.io/oauth, https:/xxxx.ngrok.io/token
    2. enable simulator-test (you may need to do this every time while changing the action project information, there is some button used to enable/disable)

Note:

1. frontend uses comet connection. After people send voice commands via their phone's google assistant, they will be sent to google server -> [ngrok tunnel server](https://ngrok.com/) -> your local server -comet> front-end to udpate the virtual device's UI.    
2. you need to wait for login field appearing while adding this Node.js service with ngrok 
3. If your node.js server restarts (ngrok ip changes)
    1. You may need to unlink on your phone's Google assistant. Steps on iPhone: `google assistant -> click hamburger button -> choose "settings" -> click "home control" item -> click add button -> search and click your service -> popup a "unlink account" button, click this button.` 
    2. You need to reset the **site url** used in https://console.actions.google.com/
4. refreshing the page will make a new session with empty data. You may need to do the above unlink & reset step. 
5. use the same project for google actions & api 
6. `sync` command does not include the detailed state of each device, only query/report-state/exec 
7. the cloud icon of each device in the webpage may automatically become on since there are some internal timers. 
8. `smart-home-app.js` is to implement Google defined API. `smart-home-provider-cloud.js` is the virtual device management backend of the [polymer](https://www.polymer-project.org/) (client-side-rendering) virtual-device front-end. The former one will call some function defined in the latter one, in order to operate those virtual devices. Their API (endpoints) are very similar. 

