Official Keyman API doc: [click me](https://help.keyman.com/developer/cloud/search/1.0/)
## Display the matched keyboard from Keyman for the currently selected BCP-47 tag [#153](https://github.com/eddieantonio/predictive-text-studio/issues/153)
- To retrieve associated scripts of a language can be query by 
`https://api.keyman.com/search/?q=[Language Name]`
#### Example: 
The API returns a list of scripture that is associated with **Plains Cree** and 
**GET**: `https://api.keyman.com/search/?q=Plains Cree`
**Returning object** 
```
{
    "languages": [
        {
            "id": "crk",
            "name": "Cree, Plains (Plains Cree)",
            "keyboards": [
                "fv_plains_cree",
                "km_cree",
                "nrc_crk_cans"
            ]
        }
    ],
    "keyboards": [
        {
            "id": "nrc_crk_cans",
            "name": "ᓀᐦᐃᔭᐍᐏᐣ (Cree Syllabics)",
            "license": "mit",
            "version": "1.2.0",
            "helpLink": "https://help.keyman.com/keyboard/nrc_crk_cans",
            "encodings": [
                "unicode"
            ],
            "languages": {
                "crk-cans": {
                    "scriptName": "Unified Canadian Aboriginal Syllabics",
                    "displayName": "Plains Cree (Unified Canadian Aboriginal Syllabics)",
                    "languageName": "Plains Cree"
                }
            },
            "authorName": "Eddie Antonio Santos",
            "jsFileSize": 67011,
            "jsFilename": "nrc_crk_cans.js",
            "sourcePath": "release/nrc/nrc_crk_cans",
            "authorEmail": "Eddie.Santos@ncr-cnrc.gc.ca",
            "description": "A syllabics keyboard for ᓀᐦᐃᔭᐍᐏᐣ (nêhiyawêwin/Plains Cree/Cree Y-dialect).",
            "packageFileSize": 403673,
            "packageFilename": "nrc_crk_cans.kmp",
            "packageIncludes": [
                "documentation",
                "welcome"
            ],
            "platformSupport": {
                "ios": "full",
                "android": "full",
                "mobileWeb": "full",
                "desktopWeb": "full"
            },
            "lastModifiedDate": "2020-11-24T16:56:10.721Z",
            "minKeymanVersion": "10.0"
        },
        Note: Omitted the full array 
    ]
}
```
