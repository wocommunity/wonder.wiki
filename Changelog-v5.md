This changelog highlights some of the major changes. For the full list of updates have a look at the commit logs or use the compare link of a specific Wonder version below. 

## wonder-5.8.2

* Ajax framework is more HTML5 compliant
* Update metadata extractor to 2.6.2 in ERAttachment
* Cleanup of ERXStyleSheet
* Starting new DirectToWeb framework, ERMootoolsDirectToWeb, based on ERModernDirectToWeb that will use MooTools in place of the Prototype Framework
* Small fixes on ERXPartials
* Changes ERXPartialsExampleApp to use H2 out of the box
* Make sure to preserve the session when resetting caches in ERD2WSwitchComponent
* Adapt ERXTask for usage with Callable
* Replace deprecated interfaces in ERXFutureTask
* Add required libraries to build ERAttachment with Maven 
* Some cleanup and code copy in concurrency classes
* Adding a listener to the method that times all SQL expressions.
* Tidies up Javadocs
* Various little changes

**&#187; [see all changes since 5.8.1](https://github.com/projectwonder/wonder/compare/wonder-5.8.1%E2%80%A6wonder-5.8.2)** 

## wonder-5.8.1

* add support to qualify/sort EOs by hidden PK attribute in-memory [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/9b68bfaa06d3aff4ff4b94c6d9ec444f31044e50)
* the H2 adaptor uses native sequences for PK creation instead of the EO_PK_TABLE, if you have already PK sequences that don't follow WO naming schema the adaptor will detect and use them instead of creating new ones (until H2 supports sequence renaming) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/d6ea5b0d87748d77f2f6a3cb014116bcb5b56f54)
* ERXD2WList now propagates validation exceptions to its parent component [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/6fd2c043d90e0694de089e19182c49b5d54c0a79)
* AjaxBusySpinner was updated to [spin.js](http://fgnass.github.com/spin.js/) v1.2.6 and got an API file [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/c335dc009234852c0831be2f3d8f1a7419600a17)
* a new example application for ERXPartials [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/6337f10b3b62ea0d13e08e8a50480c6aa72659b6) and [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/944a9c7d659d5589a8d84d1f65d7a46c0e561698)
* assuming encoding of UTF-16BE for localization files in ERXLocalizationEditor (use property `er.extensions.ERXLocalizationEditor.endoding` to change it) and UTF-8 for files in ERXFileUtilities [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/38bc1e9a51b2a0e07f55d36f66bdad262e6c59da), [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/dd490f358163033ed70958eeaa36a0a7cacb64d6), [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/a0b1fba84cf44a0f0597b656ec34072ba1581c82) and [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/4f9d824a952b5813141e2759531d0fb1d88ae68e)
* add a convenience method to get the current browser object from within a component via `browser()` [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/932549273899ad99019d4f381b0ed21555a5d981)
* ERXWOBrowser got an API file [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/fbc299e9a2b0f5e3caf5bd8183389bc530b01ca5)
* ERAttachment comes with a new HTML5 multi-file drag and drop upload component [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/97cedc864d5026bb0849738630a5714136a0ddaa)
* the generic ant build file will assume UTF-8 encoded files during compilation [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/60592caf5513c90176882146ce1ea8f864427159)
* close streams after usage in various methods [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/bca5d721650c42c35fed8a563ad07e14cce87fc6) and [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/7a519d84343e45a0d888c55ae32d92fb88e01417)
* ERXRadioButtonMatrix now has a *disabled* binding [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/8dbb94aad1ff8470bf1dc7b9514c8a4a31cf217f)
* ERXMultiKey now returns a copy of its keys when you call `keys()` but you can call `keysNoCopy()` if you really want/need the old behavior [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/d7e3052a96fee1443f00fc09901d7bd57f20d27d)

**&#187; [see all changes since 5.8.0](https://github.com/projectwonder/wonder/compare/wonder-5.8.0...wonder-5.8.1)**

## wonder-5.8.0

* add property to ERCaptcha to define characters to use for captcha words [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/1d179c8154d1fb2e845a4732c428d4aca2be9670)
* add property to ERAttachment to define the root path for file attachments [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/9083bf229fff11bb450f96acef3ad17f14485d84)
* utility method `ERXComponentUtilities.appendHtmlAttributes(associations, excludeKeys, response, component)` to add all present associations as HTML attributes except those of excludeKeys [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/3b2d8b3cc7b732a83f6584275c48b82f54bd06b6)
* fix for saving IPv6 addresses to PostgreSQL [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/b60aa9721a069bb2c9f472aa2b7ce36ceb62dffb)
* property to log during startup before log4j has been setup has been changed from *ERXApplication.Loader* to *er.extensions.appserver.projectBundleLoading*, to enable that logging you have to set it to *DEBUG* [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/c9e9a3a6077090d803a78065bbb32b78fc2684c8)
* the EGWrapper class from Excel Generator creates a more compatible response [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/e15557ad01c8e412b6ef8ecbfb6220ad92efda9d)
* add HTML5 input component *ERXWOEmailField* [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/704600099dd0437a21d71ee3dd78845962202dbf)
* component *ERQMRadioList* got a *disabled* binding [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/805fcf95891160d53745af042ecffd6d1ea5a4f5)
* component *ERQMInputTel* creates a link on the iPhone to make the telephone number "touchable" [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/1375d7ac39b244d4e9531f7f33a16f6c259135ba)
* component *ERQMInputMail* creates a link beginning with *mailto:* [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/465433b7861adeca5c3c4de2dc0e174ec8df5b41)
* JSONP support added for ERRest. Set the property `ERXRest.allowJSONP=true` to enable it [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/9b6140e1ca7816a2d48544df9dd828eb1b762c84)
* new D2W component *ERDDisplayHint* to display hint text [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/d5af184a4b088930958201eead456a60023d2433)
* component *ERD2WDisplayURL* now only generates a link if there is a non null href [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/0d4f2a9cc866fac1a94bf38635d62c3b03e0b878)
* fix `ERXPropertyListSerialization.jsonStringFromPropertyList()` to produce correct unicode characters [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/9ae447a48495c8a50ad66e41815874e78ca8837a)
* added utility method `ERXEOAccessUtilities.isUniqueFailure()` to check if an exception was a DB unique failure [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/e33b0819d466c067f7a8910d0bf05222507fee86) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/0d672dd88e64ecf822e549b7aca008a44d4910d1)
* added some utility classes to get data from a remote URL [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/5336768007971d093934c29c51ccdf64329b6c20)
* added class *ERXAccessPermission* and interface *IERXAccessPermissionInterface* to make access permission handling with D2W easier [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/c1d9b3df4697dd4ef9f52230a8bec3b8ece3e6bd) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/ace1ae91c78182bade7aa3d96d62eb2dec94b434)
* new framework *ERFirebug* that adds [Firebug Lite](http://getfirebug.com/firebuglite) to your pages if you drop in *&lt;wo:ERFirebug /&gt;* [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/0253e03fb581dab463b0de2dfd9a90275e4e69f5)
* fix for `ERXComponentUtilities.templateUrl()` to work with bundle-less builds [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/efb28f254ca4aa0582f5ce4d8e8823b7bb16b3b8)
* the H2 adaptor now supports CLOB columns [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/68e9de2f68f5ccaf5b4134428998af70537dd6dc)
* wotaskd now has REST routes [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/f5c4bc73c449a5343afcbbd318ac330a20098213) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/21206125336dd6f579bd064ab99adf2a30872069) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/fe5447b895cb7e26bad2d5f401a204e704ff5064)
[(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/41d322fc4123251680bce76685d2f41d3b5fcdfe)
* utility method to check if a certain framework is present and has already been initialized: `ERXFrameworkPrincipal.hasFrameworkInstalled(frameworkName)` [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/fa3babc3f088dfcd061c7bda94e51df95ba2dd30)
* add x-requested-with in requests for the JSONRPCClient [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/2e58ed117f4849a6a6d6e005d01c2ca50c046ecc)
* add variant of `ERXEOAccessUtilities.createAggregateAttribute()` that supports distinct [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/175278c3c272208d643b057c3bea4a34b0c0e57d)
* added TextSearchDemo example from WOWODC 2010 [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/6276b4f168c990ebca4c95f68b36fe494e476eb6)
* *ERXAndQualifier* and *ERXOrQualifier* now have a varargs constructor [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/db907cc820a9131503eef101287273d971d5e944)
* when registering your REST routes at startup you will now get an error if you have a duplicate URL pattern [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/54ae9ed2e31b9f40120e81984e8b2ba5c7e8adca)
* fix bug in `ERXSQLHelper.rowCountForFetchSpecification()` when entity has a derived attribute that contains the string "from" [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/dd370d81d65c38273035e8bd8a32fde5714dc0ea)
* fix bug in PostgreSQL, FrontBase and DB2 adaptor when you have an expression with more than 9 joins [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/520096249d63629a6c147da8869cd5f175454a78) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/956af748b8659638526f93db7bda971d5e692156)
* updated some libraries:
	* jUnit from 4.8 to 4.10
	* slf4j from 1.6.5 to 1.6.6
	* log4j from 1.2.16 to 1.2.17
	* commons-cli from 1.1 to 1.2
	* commons-io from 1.4 to 2.2
	* [Apache HttpClient](http://hc.apache.org/httpcomponents-client-ga/index.html) from 4.1.3 to v4.2.1
	* joda-time from 1.6.2 to 2.1
	* H2 from 1.3.167 to 1.3.168
	* javassist from 3.11 to 3.16.1
	* javamail from 1.4.2 to 1.4.5
* EOQualifier.QualifierOperatorContains selector will return the same result as SQL evaluation when used in-memory [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/ea23f97a2d18455fba38d496e0ee348aee41b0c0)
* new component CCGoogleAnalytics [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/9bd532752de7220c9cdbf7e4330f1614582da198)
* new framework ERXiss to work with XML based on a [simple XML parsing/building library](https://github.com/mschrag/xiss) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/2f13b2aa26886bf29451bae91f66b88b1f7148dd)
* new facet filter for D2W [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/03d956df6a7aedafe18bbc35a0a61071311cb040)
* many of other improvements and many minor code/documentation fixes

**&#187; [see all changes since 5.7.1](https://github.com/projectwonder/wonder/compare/wonder-5.7.1...wonder-5.8.0)**

## wonder-5.7.1

* ERXFetchSpecification lets you set a [fetch range](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/extensions/eof/ERXFetchSpecification.html#setFetchRange(com.webobjects.foundation.NSRange\)) which is currently supported by the MySQL plugin [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/d4cae2f9ef81a65850923c07316da7d58095a7ee)
* methods to access bindings via WOAssociation object have been moved from AjaxUtils to ERXComponentUtilities [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/366b54359cc0d070c4eec21411e8a1a3984f99b2)
* new ERXDynamicElement class as base class for dynamic elements [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/84661f558e4cc3bdd0feb462df7ee92b398f8575)
* added support of multi level folders in the key of
ERS3Attachment [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/197eea9a53274a1ac57cbe9c314a1d0a46552f43)
* fixing a 1:N relationship bug in ERRest [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/a4c3bd7f35814407b6ee039d6e6c12d5aeb48ff1)
* SQL fix for H2 plugin for dropping a NOT NULL constraint [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/e53ac3e6a252fa85e2cc4591487cb641bb23e603)
* CCGoogleMaps component uses correct transport protocol to talk to Google server [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/e1fa64b89651f6dc89db093eff5988277c27e373)
* [custom prototype entity naming schema](http://jenkins.wocommunity.org/job/Wonder/javadoc/com/webobjects/eoaccess/ERXModel.html) is now usable for Derby and H2 plugins [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/6a08b83108efc44bf6d6489702d234ce82fab01a)
* better logging in WOTaskd and some documentation in the properties file [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/777b88bc3c05414c615316d601f8d3aa3e7af48f)
* new framework [ERQuartzScheduler](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/quartzscheduler/foundation/package-summary.html) that can be used to manage threaded background tasks using the [Quartz scheduler](http://www.quartz-scheduler.org/) [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/18ecfe88c9c03ba0f02025c0b71e7b69125b0e3c)
* many of other improvements and many minor code/documentation fixes

**&#187; [see all changes since 5.7.0](https://github.com/projectwonder/wonder/compare/wonder-5.7.0...wonder-5.7.1)**

## wonder-5.7.0

* you can define which class to use for editing contexts by setting the property *er.extensions.ERXEC.editingContextClassName* [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/f3d98b853b048d57dec26b9986b2b8617fe8b5c8)
* MooTools got a MTAjaxInPlace component [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/71376e40d91f9ca16ecf9d7d5c45b81381caf393)
* ERXApplication has a hook *_rewriteResourceURL(String url, WODeployedBundle bundle)* where you can change URLs generated by ERXResourceManager [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/bc2e448cbbd85d38ee74170f33b0727a09e37ee9)
* ERXMultiKey now has a varargs constructor: `new ERXMultiKey(obj1, obj2, obj3)` [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/e9c5a8278a8511aa2f75578276d73de60bfe3f4c)
* AjaxModalDialog prevented the use of the space key in editable elements [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/851f2f00720f811cfb661014ddaadc9e2a72ffbf)
* add some jodatime support to PostgreSQL adaptor [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/2958b3d136fe945c037777c2c81bbb01870447d8)
* AjaxGMap has been deprecated in favor of new CCGoogleMap component [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/4bbd10cc8ab550a519d6f66538b8f6a991f4ade0)
* ERXDisplayGroup allows better manipulation of its selection [(see&nbsp;commit)](https://github.com/projectwonder/wonder/commit/1d8b0be4772537bf35723e135ce1ba543838de57)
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
* lots of other improvements and many minor code/documentation fixes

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