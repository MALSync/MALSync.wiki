### Initial Build
First clone the repository to a folder.

Linux:
```
npm install   
npm run build
```
Windows:
```
npm install   
npm run build:win
```
The userscipt and webextension can then be found in the `dist` folder.

### Dev
After the initial build it possible to use one of the following commands for faster and automatic building on file change. 
```
npm run dev:webextension:userscript
```

The extension has 3 separate parts. But the content is probably the most important one for you.
```
npm run dev:webextension:content
npm run dev:webextension:popup
npm run dev:webextension:background
```
### Adding new page [TODO: Extend Description]
Example: https://github.com/lolamtisch/MALSync/commit/718f78f1970fe83122ad4c71cbca1ab497ed250a  
You are free to add support for new pages, but you will somewhat be responsible to fix it. Just let me know beforehand in [Discord](https://discordapp.com/invite/cTH4yaw).  
The structure can be found in the `pageInterface` in this [file](https://github.com/lolamtisch/MALSync/blob/master/src/pages/pageInterface.ts) (attributes with a `?` are optional).  
Just create a new folder for the page there, just like the other pages are implemented and then import it in this [file](https://github.com/lolamtisch/MALSync/blob/master/src/pages/pages.ts).  
The matching urls can be defined [here](https://github.com/lolamtisch/MALSync/blob/master/src/pages/pageUrls.js). Keep in mind that you will have to execute `npm run build:webextension:assets` and for the userscript to restart the dev script for the urls to take effect.