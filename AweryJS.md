# Intro
This type of extension allows you to increase the functionality of the application in many directions, from your trackers to support for third-party comments and forums. In order to start creating AweryJS you need one of the following options:
- <a href="#single-script-file">Single script file</a>
- Directory with config file and working scripts (W.I.P)
- <a href="#repositories">Repositories</a>

To use the extension in the application, go to `Settings/Content/Extensions/AweryJS/Local Repository`, press add script file and select it in your device file explorer.

# Extenison types
## Single script file
If you decide to choose this method, then the expansion will not be that big. First you need to create a new text file in format **"*.js"** in any directory. Now you need to declare a function with the following style: (it is only needed in this type of extension) 
```js
function aweryManifest() {
    return {
        title: "My First Extension!", /* Users will see this name */
        id: "com.yourname.extensionname", /* A unique id */
        version: "1.0.0", /* Required for correct updates checking */
        author: "Me" /* Optional */,
        features: [ /* An array of type string, for example: 
          "account_login",
          "video_play",
          "feed_search" */
        ]
    }
}
```

(Please note that using this method, after each change, you must manually update this file again through the settings due to system limitations.)

## Repositories
A repository is a container containing a bunch of extensions. This can be either a collection of links or a large archive with all of them. To create a repository you need to create a new file in the format **"*.json"**. It will contain the following content: 
```js
{
    "title": "My First Repository!", /* Name visible to user */
    "type": "awery_js_repo", /* Constant required in all repositories */
    "extensions": [ /* An array of type object */
        {
            "title": "My extension inside the repository", /* Title visible to the user */
            "id": "com.yourname.extensionname", /* A unique identificator same as extension's id */
            "verison": "1.0.0", /* Used to check if update is available */
            "lang": [ "en", "sp", "jp" ], /* An array of languages ​​that are contained in the extension content. Can be omitted to mark as multilingual */
            "icon": "my_icon.png", /* Optionally, path to the icon, can be URL */
            "nsfw": "none" /* One of the following: "none", "filterable", "all" */
        }
    ]
}
```

## Specification
### Features
- "account_login" - Adds an account login button and the ability to add it to a backup copy.
- "account_track" - Declares the extension as a tracker and synchronizes changes with the server.
- "search_feed" - Media search 
- "search_tags" - Search for tags to search or filter by them.
### Types
#### SearchQuery
```js
{
    query: string,
    includeTags: string[],
    excludeTags: string[]
}
```