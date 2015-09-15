This changelog highlights some of the major changes. For the full list of updates have a look at the commit logs or use the compare link of a specific Wonder version below.
For newer versions than 6.0.4 head over to the [releases page](https://github.com/wocommunity/wonder/releases) to get the respective change log.

## wonder-6.0.4

**&#187; [see all changes since 6.0.3](https://github.com/projectwonder/wonder/compare/wonder-6.0.3...wonder-6.0.4)**

## wonder-6.0.3

 * prevent a NPE in ERXGenericRecord.handleQueryWithUnboundKey() ([f0e2baa](/projectwonder/wonder/commit/f0e2baa3751ec07c8d90f11d9f4e57717b79e5d3))

**&#187; [see all changes since 6.0.2](https://github.com/projectwonder/wonder/compare/wonder-6.0.2...wonder-6.0.3)**

## wonder-6.0.2

 * partial fix for EOF snapshot problems when using nested editing contexts ([#342](/projectwonder/wonder/pull/342))
 * added prototypes for EONeo4J ([#370](/projectwonder/wonder/pull/370))
 * new component AjaxHoverable for tooltips ([#373](/projectwonder/wonder/pull/373))
 * new helper methods ERXStringUtilities.isBlank() and its counter part ERXStringUtilities.isNotBlank() ([#377](/projectwonder/wonder/pull/377))
 * updated ajaxupload.js for better Firefox compatibility ([#380](/projectwonder/wonder/pull/380))
 * some fixes and missing bindings for different components ([#374](/projectwonder/wonder/pull/374)) and ([#379](/projectwonder/wonder/pull/379))
 * new ERXCopyable interface and default implementation for EO copying ([#383](/projectwonder/wonder/pull/383)), [Javadoc](http://jenkins.wocommunity.org/job/Wonder/javadoc/er/extensions/eof/ERXCopyable.html)
 * improvements for WOStart on Windows ([#384](/projectwonder/wonder/pull/384))
 * ExcelGenerator now supports boolean cells ([173dace](/projectwonder/wonder/commit/173dacee7ee290e36a5d0cbae08797009d7edd05))
 * ERXFetchSpecifications fetch range is now supported by H2 and PostgreSQL ([#385](/projectwonder/wonder/pull/385))
 * some fixes for ERXEmailValidator ([ecfa4cf](/projectwonder/wonder/commit/ecfa4cf634605a7956bb0b7c94055f8c9e3001f0)), ([0eec660](/projectwonder/wonder/commit/0eec6607d1f55ad74a97fa0c6875c2790599e6d7)), ([d5f1a64](/projectwonder/wonder/commit/d5f1a64dcc454734a59d5e8a1b30cb388ab1f5b8))
 * helper methods to get class attributes and relationships from an entity ([3d6b237](/projectwonder/wonder/commit/3d6b23764bd0bb331ea9badcf024d8ea1f62477e))
 * make migrations work on data sources via JNDI ([b96cd1b](/projectwonder/wonder/commit/b96cd1b784995fa703207ea6cf6fb5fbb65d9610))
 * some fixes for URL creation in ERXRequest and ERXWOContext ([e8bbb56](/projectwonder/wonder/commit/e8bbb569f6a76002268e58f8605387d61de662bf)), ([40df909](/projectwonder/wonder/commit/40df909b9616c8213428390e005e91dea0d021cc)), ([df68d02](/projectwonder/wonder/commit/df68d02726429e2a94737a85e209eec9c98bf0c4))
 * other improvements and minor code/documentation fixes

**&#187; [see all changes since 6.0.1](https://github.com/projectwonder/wonder/compare/wonder-6.0.1...wonder-6.0.2)**

## wonder-6.0.1

 * in certain situations when working with nested editing context the snapshots were disappearing ([#342](/projectwonder/wonder/pull/342))
 * fix load order of specialized property files like Properties.database, Properties.multilanguage, … ([#333](/projectwonder/wonder/pull/333)), [wiki page](http://wiki.wocommunity.org/display/documentation/Project+Wonder+Properties+Files)
 * ERXOptionalForm was missing binding _fragmentIdentifier_ ([#351](/projectwonder/wonder/pull/351))
 * fixed resources.include.patternset for components ([#354](/projectwonder/wonder/pull/354))
 * introduced command line tools for easy building of Wonder ([d930bf9](/projectwonder/wonder/commit/d930bf9082315a5bb610f4021ed3216a894c9120))
 * image resources of Wonder have been optimized to take less disk space ([#357](/projectwonder/wonder/pull/357))
 * some jQueryMobile components got _id_ bindings ([#359](/projectwonder/wonder/pull/359))
 * UI mode of ERD2WCustomQueryBoolean is now configurable ([#319](/projectwonder/wonder/pull/319))
 * ERAttachmentFlexibleEditor and ERAttachmentLink got a _viewTarget_ resp. _target_ binding if you want to display the result in another window ([#362](/projectwonder/wonder/pull/362))
 * S3 host for ERAttachment can now be configured by property _er.attachment.s3.host_ ([#365](/projectwonder/wonder/pull/365))
 * the Apache adaptor now supports Apache 2.4 ([#367](/projectwonder/wonder/pull/367))
 * many of other improvements and many minor code/documentation fixes (really many ;-)

**&#187; [see all changes since 6.0.0](https://github.com/projectwonder/wonder/compare/wonder-6.0.0...wonder-6.0.1)**

## wonder-6.0.0

 * moved old/deprecated Eclipse projects to /Archives (You will probably need to reimport projects into Eclipse due to changed project paths!)
	* AjaxLook
	* AjaxLookExample
	* DevStudio
	* DocsByExample
	* DRGroupingTest
	* DynaReporter
	* ERCaching
	* ERDirectToRest
	* ERDivaliteExample
	* ERDivaliteLook
	* ERDivaLook
	* ERDivaLookExample
	* ERIUI
	* ERIUIExample
	* EROpenID
	* EROpenIDExample
	* ERWorkerChannel
	* JavaRESTAdaptor
	* JavaRESTAdaptorExample
	* RestExample
	* Validity
	* ValidityExample
	* ValidityModeler
	* YUI
	* YUIExample
 * Neo4JAdaptor has been refactored/updated and prototypes added ([#340](/projectwonder/wonder/pull/340), [#343](/projectwonder/wonder/pull/343))
 * JasperReport has been updated to v4.7.0 ([#309](/projectwonder/wonder/pull/309))
 * ERXStringUtilities.distance() has been deprecated in favor of ERXStringUtilities.levenshteinDistance() which has a better name and returns _int_ instead of _double_ ([#312](/projectwonder/wonder/pull/312), [#314](/projectwonder/wonder/pull/314))
 * ERAttachment was missing an icon for video/mp4 ([97fb57b](/projectwonder/wonder/commit/97fb57b7e19d776d0a8e0297b0b3258f83d6f954))
 * using ERXResponse and ERXHttpStatusCodes instead of WOResponse and simple integers ([e9302a0](/projectwonder/wonder/commit/e9302a01309dd657fe251d8823da79b76685289f))
 * switched from NSTimestampFormatter to SimpleDateFormatter in PostgresqlExpression ([baa7229](/projectwonder/wonder/commit/baa7229b2ad9788887e32c3b7c6d3367f65010b2), [889e454](/projectwonder/wonder/commit/889e454532f7ae5fb9ba424c04f3b87d48a57998), [6eb39a6](/projectwonder/wonder/commit/6eb39a6082e6986a94f7af93f25c9a5f2016cdda))
 * localize noSelectionString in ERXBooleanSelector ([#321](/projectwonder/wonder/pull/321))
 * added MTAjaxAutoCompleteTestPage to MooToolsExample ([#322](/projectwonder/wonder/pull/322))
 * ERXAdaptorOperationWrapper now uses a ReentrantLock instead of the deprecated NSRecursiveLock ([d9b2502](/projectwonder/wonder/commit/d9b25027df56c50a18889028833894db2a7b5ac8))
 * several fixes and improvements to ERXStatisticsStore where you can set a custom IERXEOExecutionListener ([1758a8b](/projectwonder/wonder/commit/1758a8b30d2ee67cade23520fe6b4d198cb1bee4), [7edd825](/projectwonder/wonder/commit/7edd825baaa6cfa62ae2d3832c0874ee7408f50b), [496d108](/projectwonder/wonder/commit/496d1080c1afbf2efa7aa1fa804752f6f8ee7fd9), [5917b0f](/projectwonder/wonder/commit/5917b0f7e5cb0b1da78f90d3713b19ce82f6c217), [8326f88](/projectwonder/wonder/commit/8326f88d8350e0c515fb2c0ce32139093778398f), [fab851e](/projectwonder/wonder/commit/fab851ebd497b739685d8aa97f1ffe828cddd4df))
 * new class ERXShutdownHook to use for cleanup tasks during application shutdown ([#329](/projectwonder/wonder/pull/329))
 * fixed bug in ERXSequence.DatabaseSequence ([#330](/projectwonder/wonder/pull/330), [ddf1ae9](/projectwonder/wonder/commit/ddf1ae9480683a307bfcd2f32ca23ea430f4505b))
 * fixed bug in ERXBatchingDisplayGroup.rowCount when used with an object array ([#332](/projectwonder/wonder/pull/332), [1e318ba](/projectwonder/wonder/commit/1e318bafa861fad8cc39d1d94bfe27f8d1d416e2))
 * optimization of ERXEOAccessUtilities.batchFetchRelationship ([0172f97](/projectwonder/wonder/commit/0172f970fd2f4fb889029a59e83d5ec35bdca7ba))
 * drop support of WO 5.3.3 and previous ([#336](/projectwonder/wonder/pull/336), [40bc9da](/projectwonder/wonder/commit/40bc9da1cbd57b67e0f52477643025ca74a85728), [65205bb](/projectwonder/wonder/commit/65205bbb6d02c644b2bdeaf1a5062900818ed691))
 * adding startup scripts for JavaMonitor and wotaskd on RedHat/CentOS/Fedora and Ubuntu ([#337](/projectwonder/wonder/pull/337))
 * ERXProperties.versionStringForApplication and ERXProperties.versionStringForFrameworkNamed returned wrong version ([6776b2b](/projectwonder/wonder/commit/6776b2b4e8918d5e35fcb5ad618f13411fcec886))
 * preserve query string in generated long response URLs if present ([91318cc](/projectwonder/wonder/commit/91318ccc328069f1c3682080c906ba877ff097d5))
 * ERXRandomGUID now uses log4j for loggin ([326fee1](/projectwonder/wonder/commit/326fee11937ec386a73e83b7359c6b4a7d1ac291))
 * added support for joda LocalDateTime class in ERRest ([477a9e0](/projectwonder/wonder/commit/477a9e02a112fc273660835be25b57bb552878dd))
 * new tool for running WO Apps under Windows ([#345](/projectwonder/wonder/pull/345))
 * updates to jQueryMobile ([#346](/projectwonder/wonder/pull/346))
 * ERXPartialBaseModel, ERXPartialsExampleModel and ERXPartialsExampleApp are now built by ant ([a2f3acb](/projectwonder/wonder/commit/a2f3acb4e1c06b4746c57c773f278893b639bdad))
 * many of other improvements and many minor code/documentation fixes

**&#187; [see all changes since 5.8.2](https://github.com/projectwonder/wonder/compare/wonder-5.8.2...wonder-6.0.0)**