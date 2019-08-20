Localization is stored in the server 

# Tables:

## Localization
* key
* value
* langID

## Versioning
* table (Localization)
* version


when user client logs in it checks the version of the localization and compares if the version is current or not
if not then it downloads the latest localization from the server then store it locally in the app so it can be accessed anytime the purpose of this is to avoid publishing new app when new localization update is made which is a pain for most developers
to tell you the truth i find this a pain as well so i made this system to fix the problems i have during development

## Server:
https://github.com/ljbdelacruz/NodeJS_BareBone/tree/ClientLocalization






 

