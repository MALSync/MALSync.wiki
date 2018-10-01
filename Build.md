### Initial Build
```
npm install   
npm run build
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
