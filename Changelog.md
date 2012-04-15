This changelog highlights some of the major changes. For the full list of updates have a look at the commit logs. 

## wonder-5.5.1

* you can use ERXKey objects to set the prefetching key paths for an ERXFetchSpecification [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/297c5b088ededcd6686983d76caf86ee4350f41d)
* SQL comments will be ignored when executing raw SQL text via ERXJDBCUtilities (e.g. when executing an SQL file via ERXJDBCUtilities.executeUpdateScriptFromResourceNamed()) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/6542f28ea34dee3396e69fc963fefe69c8f6a00b)
* ERXFlickrBatchNavigation did display a wrong value for displayNameCount when using an ERXBatchingDisplayGroup [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/e51ea9295e0b767cf7609af89f5e1727d6665a64)
* ERXSimpleTemplateParser uses the same procedure as NSDictionary to resolve key paths. This fixes a bug that prevented usage of keys containing dots within property files that pointed to another property [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/f83b55f78e6923040a4bd8d47037f6e31ca2b71e)
* ERAttachment had problems with database attachments having special characters in their filename [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/b5852c3983d278eac1aca6818b8c6d61e8369edb)
* MooTools framework got a new Lightbox/Slimbox component called MTMediaBox. Look at the MooToolsExample project for an example usage. [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/f89b421511cb65f8778cff6366d150ede0eb92c2)
* MooTools framework got an AjaxInPlace component called MTAjaxInPlace. Look at the MooToolsExample project for an example usage. [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/e1c6e22995c8dbb3010183d81e88208c3a37f454)
* several small bugfixes / code cleanup / javadoc changes
* we got some Japanese javadocs! If your system/browser language is set to prefer Japanese the javadoc pages will switch automatically from English to Japanese texts where available

## wonder-5.5.0

* A new ajax framework MooTools has been introduced that is based on the [MooTools](http://mootools.net) javascript library instead of [prototype](http://prototypejs.org) and [scriptaculous](http://script.aculo.us/). This new and the existing Ajax frameworks are mutually exclusive though so you have to choose one for your project. [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/c60b9fb915346983d1cdc541b9a9df0710726fef)
* Speaking of ajax frameworks: prototype has been updated to v1.7 and scriptaculous to v1.9.0 [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/f406e0ec708cfe3df0712d53635238d013a185e2)
* AjaxDatePicker now supports localization of day and month names if you have appropriate translations in your Localizable.strings file. It has already a set of default day and month names so it is not needed anymore to pass those bindings to this component. [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/c8b999cbc96f7800db27541bfa0775a09bec5776)
* the MySQLPlugin adds support for the BINARY keyword in fetches. This feature is disabled by default but you can enable it by setting the property `com.webobjects.jdbcadaptor.MySQLExpression.enable=true` [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/9995ba2f2c8d1f485dd4a6b5ecb6de3325214370)

and many minor code/documentation fixes

## wonder-5.4.4

* If you have localized EO attributes using [ERXLanguages](http://wiki.wocommunity.org/display/WO/Development-Localization+and+Internationalization#Development-LocalizationandInternationalization-LocalizedEOAttributes) you can now use the new ERXKey constructor that takes the attribute name and the locale string, i.e. `ERXKey frenchCountryNameKey = new ERXKey(Country.NAME_KEY, Locale.FRENCH.getLanguage());` which will represent the attribute named "name_fr" [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/75b19aad446882be6965f3a4cc23c385f81b61fd)<br />
if you already have an ERXKey for the base attribute you can do even shorter: `ERXKey frenchCountryNameKey = Country.NAME.loc(Locale.FRENCH);` [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/0ca8ca43b36a2775bf8dcb63dfd2c3345fc203c2)
* Starting a WO application within Eclipse on a fixed port will now shutdown an already running instance on the very same port if you had forgot to stop it manually. [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/2c6a64fa116f2669d62ea506a6cafe560f184611)
* ERXBrowserFactory has better fallback for uncommon user agent string to ERXBrowser.UNKNOWN_VERSION [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/e1b89553b61aa975b11d89a99c245f8d516564e1)

and many minor code/documentation fixes

## wonder-5.4.3

see all those 11000 commits in git ;-)