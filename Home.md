Welcome to the smart-home-nodejs wiki!

Some voice commands:
- exec: Increase reading lamp brightness
- query: what is the brightness of table lamp

references:
- https://developers.google.com/actions/smarthome/
- http://techdiy.tk/2018/05/08/Google%20Assistant%20Smart%20Home%20%E7%B0%A1%E4%BB%8B/

Flow:
1. https://console.actions.google.com/
 create a project for actions: e.g. SmartHomeTest. Then choose Home Control 
2. https://console.cloud.google.com/, enable Graph API, choose the same project, get API key to replace the key in `config-provider.js`, this key is for `REQUEST_SYNC`. Without this, users will not see the new & added devices. 
3. https://console.cloud.google.com/apis/credentials, create a service account for the same project, replace jwt-key.json
4. `npm install` (prerequisite)
5. `npm start, get the site url, use the pre-filled account to login
6. add virtual device(s) on this website (this step can be done later)
7. https://console.actions.google.com/, in your project, fill invocation, account linking by using the **site url**
8. enable test (you may need to do this every time while changing the action project information)

Note:

1. frontend uses comet connection 
2. you need to wait for login field appearing while adding this Node.js service with ngrok 
3. oauth server's  client ID and client Secret is hard coded 
4. If your node.js server restarts (ngrok ip changes)
    1. You may need to unlink on your phone's Google assistant. Steps on iPhone: `google assistant -> click hamburger button -> choose "settings" -> click "home control" item -> click add button -> search and click your service -> popup a "unlink account" button, click this button.` 
    2. You need to reset the **site url** used in https://console.actions.google.com/
5. refreshing the page will make a new session with empty data. You may need to do the above unlink & reset step. 
6. use the same project for google actions & api 
7. `sync` command does not include the detailed state of each device, only query/report-state/exec 