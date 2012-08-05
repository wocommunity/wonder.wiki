This changelog highlights some of the major changes. For the full list of updates have a look at the commit logs or use the compare link of a specific Wonder version below. 

## wonder-5.7.0

* you can set a [ValidationDelegate](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/directtoweb/pages/ERD2WPage.ValidationDelegate.html) on a [ERD2WPage](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/directtoweb/pages/ERD2WPage.html) to customize the validation logic [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/3ecb423dd6b575451f85b5f0ced77d655411d84f)
* new ERXKey.notInObjects() and ERXQ.notInObjects() respectively as inverse to inObjects() [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/53c3071935166e7b47faac3420994107a9f4bcd0)
* new ERPersistentSessionStorage framework for storing sessions in a database. See recordings of [WOWODC2012](http://www.wocommunity.org/wowodc12/) or the [teaser on youtube](http://www.youtube.com/watch?v=wDnwUHaQ9rQ) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/60b70d4035cd36c775522b9550b71b70a74dd8da)
* Iterator of NSMutableSet now supports remove() [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/8dc60b38af3527eaddb168c592e9293db462b2a8)
* method stringIsParseableInteger moved from ERXExtensions to ERXStringUtilities [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/d74b7d9730a541f8e9eaf8762717da618bc1dfe3)
* more chaining support for sort orderings [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/65a54e2c701de0c7dc6674c5aa68ad131efd6146)
* utility method to prefix a sort ordering or an array of those with a key: `Person.COMPANY.prefix(Company.NAME.asc())` or `Person.COMPANY.dot(Company.NAME.asc())` [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/ffd3d1c829a3650d18fcb2ba0048a2aa9e5b0ffc) and [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/c149d8c3aeccfb5b49bfef552ae5b1c49ad331fc)
* [ERXNavigationItem](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/extensions/appserver/navigation/ERXNavigationItem.html) got a secure binding [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/fef119d0aa786cf48757083af96190b376300345)
* new [ERXEmailValidator](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/extensions/net/ERXEmailValidator.html) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/84db7afb76e9ec92cbb91b4b773a5122ec11f2fb)
* Japanese support for [CCDatePicker](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/coolcomponents/CCDatePicker.html) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/4b3555a83e1e16f6c7ced68d866ed5c7e215b333)
* some new HTML5 components: ERXWONumberField [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/c7e9f883177388dac71d33cdf0e6893eff8dcba7), ERXWOUrlField [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/d49c9ec5495ac9dde85e54ff0f2f662a5ab65098), ERXWOTelField [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/9f4551f87930cab99592b4bdbd8f4f253f4a8f32)
* fix for "Load Average" balancing of Apache adaptor [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/5a309c01fa595d11b2963e39209379f3538563cb)
* Apache 2.2 adaptor will forward correct request port to the instance [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/45365cbfc8f35810a5a68d7e7e2b3a9549881781)
* many improvements to JavaMonitor [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/ed0a6f5386cd9c489732f399ff164a8e6fdfc73b) and [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/d5d757ec507c255cba292b9cb4cb2bf0e5ce32ca)
* Rackspace CloudFiles support was added to ERAttachment [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/71f46ad6021e7a18cb5372fa20e43553249900b4) and [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/671cb3474d73a413d84980e3a239ef45f6077783)
* new [ERXThreadStorageAppender](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/extensions/logging/ERXThreadStorageAppender.html) to collect logging statements that should not go to normal log [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/6aa52e2ca7944da6cc7b210116e4d96d8c4aaeb3)
* new class ERXMoney [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/a0a11f4f423a959db106b106aa9675bfa4f204d5) and support classes [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/5e7671487692745e03bc1175800ee2f68dffe453) and [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/d4ce4304fc359429d801d79c5a988f6914c54d54)
* better support of NSData primary keys for REST [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/9ebe14b35c180c353668f0a5f33529df31adcbee)
* updates for many libraries:
	* commons-beanutils from 1.7.0 to 1.8.3
	* commons-codec from 1.3 to 1.6 (and moved to ERJars)
	* commons-lang from 2.5 to 2.6
	* H2 from 1.3.151 to 1.3.167
	* selenium-core from 0.8.3 to 1.0.1
	* slf4j from 1.6.3 to 1.6.5
* add some jodatime LocalDate support to REST [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/596abf7c7a86affaaafcaa005e4c1d9c7cb9788f)
* the MySQL plugin now has better support of JOINs, table/column name quoting (use the property `com.webobjects.jdbcadaptor.MySQLExpression.enableIdentifierQuoting=true` for that) and separating SQL commands in log output (use the property `com.webobjects.jdbcadaptor.MySQLExpression.enableLinePerClause=true` to enable that) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/1aff8124f38aef742cade9c78dad82b9292d78ca)
* classes use `WOApplication.application().sessionIdKey()` instead of hardcoded *wosid* [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/fc667718090d3c446a03fa5127727f4e8cbc19ed)
* new `ERXResponse(int)` constructor, if you want to return just a status code [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/8038c22a5b7e7ed3d9f16619cc32621c234cff4e)
* loading CSS resources during Ajax call for initially hidden components should be fixed [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/e7b57a9816af65b6b7b422b5abcc50f06ecab099)
* ERXEnterpriseObjectCache will localinstance any EOs in the qualifier passed in to get cached objects [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/2a5fe02566ae17f97d9b27b22cf9eccae76716dd)
* new BCrypt hashing system based on Bruce Schneier's Blowfish cipher [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/29ea15c608639ba6f0c7f63ec72105241ce8c468)
* validation templates using *@@value@@* have been changed to *@@escapedValue@@* to prevent XSS attacks [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/15e0b78f064e83aced3382fc26efb2c426c14ec5)
* new [Neo4J](http://neo4j.org/) adaptor [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/c3df2b2362f5706ab47c85d785158f470e0e523a)
* and many minor code/documentation fixes

**&#187; [see all changes since 5.6.0](https://github.com/projectwonder/wonder/compare/wonder-5.6.0...wonder-5.7.0)**

## wonder-5.6.0

* [ERMD2WEditToOneTypeAhead](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/modern/directtoweb/components/relationships/ERMD2WEditToOneTypeAhead.html) adds support to hide _new_ and _inspect_ buttons via rules [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/f1674730c288ccba46b95ba6fca92ef2d0fa64c2)
* add fallback to valueForKeyPath for [ERXToManyQualifier](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/extensions/eof/qualifiers/ERXToManyQualifier.html) if valueForKey didn't return a result. This fixes unexpected results when using that qualifier in memory [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/c6faf31eb6229d5e5747ff69d260a5a78a3106df)
* when using a single integer primary key for tables in FrontBase a default clause will be set for that column matching behavior of the PostgreSQL plugin [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/ecf43067989b268ce60868192eb99bebd79b2842)
* [ERXRedirect](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/extensions/appserver/ERXRedirect.html) now has a flag if you want the sessionID to be included in the URL for direct actions [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/4e2898aa2e907bd45183c63127b95cc3d51aa75d)
* [ERXDirectAction](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/extensions/appserver/ERXDirectAction.html) will now return a 403 response for direct actions requiring password authentication that were denied. If you have overridden some of the methods check their return type as now all direct actions return WOActionResults instead of WOComponent [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/dfce79ac6fba4354e4fdea4fdbc8495c1ee814ec) and [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/33416cec2ff32cce447484e3b623619398638881)
* you can now set the property `er.extensions.ERXJavaScript.hideInComment=false` to globally prevent the insertion of a comment tag within script tags in [ERXJavaScript](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/extensions/components/javascript/ERXJavaScript.html) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/780153af3a119913dfbe7c170a1219b5062572c3)
* the ERAttributeExtension framework needs to come before the JavaEOAccess framework on the classpath to be functional, if the order is wrong an error message is written to the log now [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/52407b9ed6f85596a1e316ec465a25342d43f229)
* added a class to check files or streams for viruses [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/e51eb58d0300188a5b05b9c68e440f76bbb1494d)
* added ERPDFExamples project to demonstrate the usage of ERPDFGeneration
* and many minor code/documentation fixes

**&#187; [see all changes since 5.5.2](https://github.com/projectwonder/wonder/compare/wonder-5.5.2...wonder-5.6.0)**

## wonder-5.5.2

* added support for qualifiers with one join to [ERMemoryAdaptor](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/memoryadaptor/ERMemoryAdaptor.html) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/4b272a9331133054cc87cafa7633c01e7f682354)
* fix [AjaxDefaultSubmitButton](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/ajax/AjaxDefaultSubmitButton.html) as in IE < 9 the action of the enclosing form was called instead of its own action [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/dd58e667cbc389bb014a917abfe0537366a09027)
* [AjaxFlickrBatchNavigation](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/ajax/AjaxFlickrBatchNavigation.html) has been changed to match parent class [ERXFlickrBatchNavigation](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/extensions/batching/ERXFlickrBatchNavigation.html) in its behavior and supported bindings. _Be aware that if there are no batches now no navigation will be rendered anymore!_ [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/ea506366819e0139e857c1f77cae08d46fb2ee1e)
* added utility methods to [ERXStringUtilities](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/extensions/foundation/ERXStringUtilities.html) to parse a string to Integer or Long returning _null_ instead of an exception if it failed [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/96300ad88281a081aa542b7f9268d352e9f695a5)
* some minor fixes to Javascript support of AjaxFlexibleUpload [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/280d46c8811efc93482068749ff24df2696916c9)
* and many minor code/documentation fixes

**&#187; [see all changes since 5.5.1](https://github.com/projectwonder/wonder/compare/wonder-5.5.1...wonder-5.5.2)**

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

**&#187; [see all changes since 5.5.0](https://github.com/projectwonder/wonder/compare/wonder-5.5.0...wonder-5.5.1)**

## wonder-5.5.0

* A new ajax framework MooTools has been introduced that is based on the [MooTools](http://mootools.net) javascript library instead of [prototype](http://prototypejs.org) and [scriptaculous](http://script.aculo.us/). This new and the existing Ajax frameworks are mutually exclusive though so you have to choose one for your project. [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/c60b9fb915346983d1cdc541b9a9df0710726fef)
* Speaking of ajax frameworks: prototype has been updated to v1.7 and scriptaculous to v1.9.0 [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/f406e0ec708cfe3df0712d53635238d013a185e2)
* AjaxDatePicker now supports localization of day and month names if you have appropriate translations in your Localizable.strings file. It has already a set of default day and month names so it is not needed anymore to pass those bindings to this component. [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/c8b999cbc96f7800db27541bfa0775a09bec5776)
* the MySQLPlugin adds support for the BINARY keyword in fetches. This feature is disabled by default but you can enable it by setting the property `com.webobjects.jdbcadaptor.MySQLExpression.enable=true` [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/9995ba2f2c8d1f485dd4a6b5ecb6de3325214370)
* and many minor code/documentation fixes

**&#187; [see all changes since 5.4.4](https://github.com/projectwonder/wonder/compare/wonder-5.4.4...wonder-5.5.0)**

## wonder-5.4.4

* If you have localized EO attributes using [ERXLanguages](http://wiki.wocommunity.org/display/WO/Development-Localization+and+Internationalization#Development-LocalizationandInternationalization-LocalizedEOAttributes) you can now use the new ERXKey constructor that takes the attribute name and the locale string, i.e. `ERXKey frenchCountryNameKey = new ERXKey(Country.NAME_KEY, Locale.FRENCH.getLanguage());` which will represent the attribute named "name_fr" [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/75b19aad446882be6965f3a4cc23c385f81b61fd)<br />
if you already have an ERXKey for the base attribute you can do even shorter: `ERXKey frenchCountryNameKey = Country.NAME.loc(Locale.FRENCH);` [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/0ca8ca43b36a2775bf8dcb63dfd2c3345fc203c2)
* Starting a WO application within Eclipse on a fixed port will now shutdown an already running instance on the very same port if you had forgot to stop it manually. [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/2c6a64fa116f2669d62ea506a6cafe560f184611)
* ERXBrowserFactory has better fallback for uncommon user agent string to ERXBrowser.UNKNOWN_VERSION [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/e1b89553b61aa975b11d89a99c245f8d516564e1)
* and many minor code/documentation fixes

**&#187; [see all changes since 5.4.3](https://github.com/projectwonder/wonder/compare/wonder-5.4.3...wonder-5.4.4)**

## wonder-5.4.3

see all those 11000 commits in git ;-)