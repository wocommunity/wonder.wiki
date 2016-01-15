## Description

This page describes how you can migrate a Wonder 6 project to the current Wonder 7 release. As Wonder 7 removes deprecated parts of Wonder 6 this guides you through necessary code changes or highlights dropped classes/methods/components/… so you can safely identify the parts of your project to change.

***

### Changed Code

* `ERXHttpStatusCodes.STATUS_FORBIDDEN` changed to `ERXHttpStatusCodes.FORBIDDEN`
* most of logger objects have been converted from log4j to slf4j. See https://wiki.wocommunity.org/display/documentation/Wonder+Logging for more info on logging in Wonder. This implies that:
  * there is no FATAL level anymore, use ERROR instead
  * logger objects should all be _private static final_ now. If you used logger objects from parent or different class redeclare them within your class. The log framework caches logger objects so you won't create additional instances that way.

### Removed Code

| old syntax | new syntax |
| --- | --- |
| AjaxModalDialog.update(WOContext) | AjaxModalDialog.update(WOContext, String) |
| AjaxModalDialog.setTitle(WOContext, String) | AjaxModalDialog.update(WOContext, String) |
| ERCMailMessage.setReadAsBoolean(boolean) | ERCMailMessage.setIsRead(Boolean) |
| ERCMailMessage.isReadAsBoolean() | ERCMailMessage.isRead() |
| ERD2WDirectAction.primaryKeyFromRequest() | ERD2WDirectAction.primaryKeyFromRequest(EOEditingContext, String) |
| ERDirectToWeb.printerFriendlyPageForD2WContext(D2WContext, WOSession) | ERD2WFactory.erFactory().printerFriendlyPageForD2WContext(D2WContext, WOSession) |
| ERDirectToWeb.csvExportPageForD2WContext(D2WContext, WOSession) | ERD2WFactory.erFactory().csvExportPageForD2WContext(D2WContext, WOSession) |
| ERDirectToWeb.pageForTaskSubTaskAndEntityNamed(String, String, String, WOSession) | ERD2WFactory.erFactory().pageForTaskSubTaskAndEntityNamed(String, String, String, WOSession) |
| ERDirectToWeb.queryPageWithFetchSpecificationForEntityNamed(String, String, WOSession) | ERD2WFactory.erFactory().queryPageWithFetchSpecificationForEntityNamed(String, String, WOSession) |
| ERDirectToWeb.errorPageForException(Throwable, WOSession) | ERD2WFactory.erFactory().errorPageForException(Throwable, WOSession) |
| ERDSavedQueriesComponent.originalEOKVArchiningTimestampSupport | ERDSavedQueriesComponent.originalEOKVArchivingTimestampSupport |
| ERDSavedQueriesComponent.newEOKVArchiningTimestampSupport | ERDSavedQueriesComponent.newEOKVArchivingTimestampSupport |
| ERD2WTabInspectPage.nextTab() | ERD2WTabInspectPage.nextTabAction() |
| ERD2WTabInspectPage.previousTab() | ERD2WTabInspectPage.previousTabAction() |
| ERXExtensions.removeHTMLTagsFromString(String) | ERXStringUtilities.removeHTMLTagsFromString(String) |
| ERXExtensions.capitalize(String) | ERXStringUtilities.capitalize(String) |
| ERXExtensions.plurify(String, int, String) | ERXLocalizer.localizerForLanguage(String) and then ERXLocalizer.plurifiedString(String, int) |
| ERXExtensions.safeEquals(Object, Object) | Objects.equals(Object, Object) |
| ERXExtensions.safeDifferent(Object, Object) | Objects.equals(Object, Object) |
| ERXExtensions.stringIsParseableInteger(String) | ERXStringUtilities.stringIsParseableInteger(String) |
| ERXExtensions.intFromParseableIntegerString(String) | ERXValueUtilities.intValue(Object) |
| ERXExtensions.substituteStringByStringInString(String, String, String) | ERXValueUtilities.intValue(Object) |
| ERXExtensions.htmlFormatter() | ERXSimpleHTMLFormatter.formatter() |
| ERXExtensions.bytesFromFile(File) | ERXFileUtilities.bytesFromFile(File) |
| ERXExtensions.stringFromFile(File) | ERXFileUtilities.stringFromFile(File) |
| ERXExtensions.stringFromFile(File, String) | ERXFileUtilities.stringFromFile(File, String) |
| ERXExtensions.lastModifiedDateForFileInFramework(String, String) | ERXFileUtilities.lastModifiedDateForFileInFramework(String, String) |
| ERXExtensions.readPropertyListFromFileinFramework(String, String) | ERXFileUtilities.readPropertyListFromFileInFramework(String, String) |
| ERXExtensions.readPropertyListFromFileinFramework(String, String, NSArray) | ERXFileUtilities.readPropertyListFromFileInFramework(String, String, NSArray) |
| ERXExtensions.addWosidFormValue(String, WOSession) | ERXExtensions.addSessionIdFormValue(String, WOSession) |
| ERXExtensions.cleanString(String, NSArray) | ERXStringUtilities.cleanString(String, NSArray) |
| ERXExtensions.setSession(WOSession) | ERXSession.setSession(WOSession) |
| ERXExtensions.session() | ERXSession.session() |
| ERXApplication.useEditingContextUnlocker() | ERXEC.useUnlocker(), different property key |
| ERXApplication.traceOpenEditingContextLocks() | ERXEC.traceOpenLocks(), different property key |
| ERXApplication._createRequest(String, String, String, NSDictionary, NSData, NSDictionary) | ERXApplication.createRequest(String, String, String, Map, NSData, Map) |
| ERXApplication.isWO54() | - |
| ERXRequest.remoteHost() | ERXRequest.remoteHostAddress() |
| ERXSession.SessionWillAwakeNotification | ERXSession.SessionDidRestoreNotification |
| ERXWOContext._htmlCloseHeadTag() | ERXResponseRewriter._htmlCloseHeadTag() |
| ERXWOContext.insertInResponseBeforeTag(WOContext, WOResponse, String, String, TagMissingBehavior) | ERXResponseRewriter.insertInResponseBeforeTag(WOResponse, WOContext, String, String, TagMissingBehavior) |
| ERXWOContext.addScriptResourceInHead(WOContext, WOResponse, String, String) | ERXResponseRewriter.insertInResponseBeforeTag(WOResponse, WOContext, String, String) |
| ERXWOContext.addStylesheetResourceInHead(WOContext, WOResponse, String, String) | ERXResponseRewriter.insertInResponseBeforeTag(WOResponse, WOContext, String, String) |
| ERXWOContext.addScriptCodeInHead(WOContext, WOResponse, String) | ERXResponseRewriter.insertInResponseBeforeTag(WOResponse, WOContext, String) |
| ERXWOContext.addScriptCodeInHead(WOContext, WOResponse, String, String) | ERXResponseRewriter.insertInResponseBeforeTag(WOResponse, WOContext, String, String) |
| ERXWOContext.addResourceInHead(WOContext, WOResponse, String, String, String, String) | ERXResponseRewriter.insertInResponseBeforeTag(WOResponse, WOContext, String, String, String, String) |
| ERXWOContext.addResourceInHead(WOContext, WOResponse, String, String, String, String, TagMissingBehavior) | ERXResponseRewriter.insertInResponseBeforeTag(WOResponse, WOContext, String, String, String, String, TagMissingBehavior) |
| ERXWOContext.toSafeElementID(String) | ERXStringUtilities.safeIdentifierName(String) |
| ERXWOContext._directActionURL(WOContext, String, NSDictionary, boolean) | context._directActionURL(String, NSDictionary, boolean, int, boolean) |
| ERXWOContext.ajaxActionUrl(WOContext) | context.componentActionURL(WOApplication.application().ajaxRequestHandlerKey()) |
| ERXAjaxSession.context() | - |
| ERXLoremIpsumGenerator.randomSentence() | ERXLoremIpsumGenerator.sentence() |
| ERXSingleButton.buttonCssClass() | - |
| ERXStatelessComponent.valueForIntBinding(String, int) | ERXStatelessComponent.intValueForBinding(String, int) |
| ERXStatelessComponent.valueForBooleanBinding(String) | ERXStatelessComponent.booleanValueForBinding(String, boolean) |
| ERXStatelessComponent.valueForBooleanBinding(String, boolean) | ERXStatelessComponent.booleanValueForBinding(String, boolean) |
| ERXStatelessComponent.valueForBooleanBinding(String, ERXUtilities.BooleanOperation) | ERXStatelessComponent.booleanValueForBinding(String, ERXUtilities.BooleanOperation) |
| ERXStatelessComponent.valueForObjectBinding(String) | ERXStatelessComponent.objectValueForBinding(String) |
| ERXStatelessComponent.valueForObjectBinding(String, Object) | ERXStatelessComponent.objectValueForBinding(String, Object) |
| ERXWOBrowser.disabledInComponent(WOComponent) | ERXWOBrowser.isDisabledInContext(WOContext) |
| ERXCrypto.base64urlDecode(String) | base64Decode(String) |
| ERXCrypto.bytesToString(byte[]) | ERXStringUtilities.byteArrayToHexString(byte[]) |
| ERXCrypto.base64EncryptedString(String) | ERXCrypto.crypterForAlgorithm(ERXCrypto.DES).encrypt(String) |
| ERXCrypto.base64EncryptedString(String, Key) | ((ERXDESCrypter) ERXCrypto.crypterForAlgorithm(ERXCrypto.DES)).encrypt(String, Key) |
| ERXCrypto.decryptedBase64String(String) | ERXCrypto.crypterForAlgorithm(ERXCrypto.DES).decrypt(String) |
| ERXCrypto.decryptedBase64String(String, Key) | ((ERXDESCrypter) ERXCrypto.crypterForAlgorithm(ERXCrypto.DES)).decrypt(String, Key) |
| ERXCrypto.blowfishEncode(String) | ERXCrypto.crypterForAlgorithm(ERXCrypto.BLOWFISH).encrypt(String) |
| ERXCrypto.blowfishDecode(String) | ERXCrypto.crypterForAlgorithm(ERXCrypto.BLOWFISH).decrypt(String) |
| ERXCrypto.setSecretKeyPathFramework(String) | ((ERXDESCrypter) ERXCrypto.crypterForAlgorithm(ERXCrypto.DES)).setSecretKeyPathFramework(String) |
| ERXCrypto.setSecretKeyPath(String) | ((ERXDESCrypter) ERXCrypto.crypterForAlgorithm(ERXCrypto.DES)).setSecretKeyPath(String) |
| ERXMoneyEnums.YEN | ERXMoneyEnums.JPY |
| ERXConstant.integerForString(String) | ERXStringUtilities.integerWithString(String) |
| ERXCustomObject.isNewEO() | ERXGenericRecord.isNewObject() |
| ERXEC.saveChanges(Object) | ERXEC.saveChanges() |
| ERXEOEncodingUtilities.enterpriseObjectsFromFormValues(EOEditingContext, NSDictionary) | ERXEOEncodingUtilities.decodeEnterpriseObjectsFromFormValues(EOEditingContext, NSDictionary) |
| ERXEnterpriseObject.batchCheckConsistency() | - |
| ERXGenericRecord.isNewEO() | ERXGenericRecord.isNewObject() |
| ERXFileRepository.respository(String) | ERXFileRepository.repository(String) |
| ERXFileUtilities.writeInputStreamToFile(File, InputStream) | ERXFileUtilities.writeInputStreamToFile(InputStream, File) |
| ERXProperties.setCommandLineArguments(String[]) | - |
| ERXPropertyListSerialization.dataFromPropertyList(Object) | ERXPropertyListSerialization.dataFromPropertyList(Object, String) |
| ERXPropertyListSerialization.propertyListFromData(NSData) | ERXPropertyListSerialization.propertyListFromData(NSData, String) |
| ERXPropertyListSerialization.dictionaryForBinaryStream(InputStream) | ERXPropertyListSerialization.dictionaryWithBinaryStream(InputStream) |
| ERXPropertyListSerialization.documentForBinaryPropertyListURL(URL) | ERXPropertyListSerialization.documentWithBinaryPropertyListURL(URL) |
| ERXPropertyListSerialization.xmlStringForBinaryPropertyListURL(URL) | ERXPropertyListSerialization.xmlStringWithBinaryPropertyListURL(URL) |
| ERXPropertyListSerialization.propertyListWriteToStream(Object, OutputStream, PListFormat) | ERXPropertyListSerialization.writePropertyListToStream(Object, OutputStream, PListFormat, String) |
| ERXPropertyListSerialization.dictionaryForInputStream(InputStream) | ERXPropertyListSerialization.dictionaryWithInputStream(InputStream) |
| ERXPropertyListSerialization.dictionaryWithInputStream(InputStream) | ERXPropertyListSerialization.dictionaryWithInputStream(InputStream, String) |
| ERXStringUtilities.distance(String, String) | StringUtils.getLevenshteinDistance(String, String) |
| ERXStringUtilities.levenshteinDistance(String, String) | StringUtils.getLevenshteinDistance(String, String) |
| ERXStringUtilities.fuzzyMatch(String, String, String, String, EOEditingContext, ERXFuzzyMatchCleaner, String) | ERXStringUtilities.fuzzyMatch(String, String, String, String, EOEditingContext, ERXFuzzyMatchCleaner, NSArray) |
| ERXStringUtilities.replaceStringByStringInString(String, String, String) | StringUtils.replace(String, String, String) |
| ERXStringUtilities.stringByReplacingFirstOccurrenceOfStringWithString(String, String, String) | StringUtils.replaceOnce(String, String, String) |
| ERXStringUtilities.escapeSpace(String) | ERXStringUtilities.removeSpaces(String) |
| ERXStringUtilities.isDigitsOnly(String) | StringUtils.isNumeric(String) |
| ERXStringUtilities.isLettersOnly(String) | StringUtils.isAlpha(String) |
| ERXStringUtilities.stripHtml(String) | ERXStringUtilities.stripHtml(String, boolean) |
| ERXUtilities.addObjectToObjectOnBothSidesOfRelationshipWithKey(EOEnterpriseObject, EOEnterpriseObject, String) | ERXEOControlUtilities.addObjectToObjectOnBothSidesOfRelationshipWithKey(EOEnterpriseObject, EOEnterpriseObject, String) |
| ERXUtilities.createEO(String, EOEditingContext) | ERXEOControlUtilities.createAndInsertObject(EOEditingContext, String) |
| ERXUtilities.createEO(String, EOEditingContext, NSDictionary) | ERXEOControlUtilities.createAndInsertObject(EOEditingContext, String, NSDictionary) |
| ERXUtilities.createEOLinkedToEO(String, EOEditingContext, String, EOEnterpriseObject) | ERXEOControlUtilities.createAndAddObjectToRelationship(EOEditingContext, EOEnterpriseObject, String, String, NSDictionary) |
| ERXUtilities.createEOLinkedToEO(String, EOEditingContext, String, EOEnterpriseObject, NSDictionary) | ERXEOControlUtilities.createAndAddObjectToRelationship(EOEditingContext, EOEnterpriseObject, String, String, NSDictionary) |
| ERXUtilities.localInstanceOfObject(EOEditingContext, EOEnterpriseObject) | ERXEOControlUtilities.localInstanceOfObject(EOEditingContext, EOEnterpriseObject) |
| ERXUtilities.localInstancesOfObjects(EOEditingContext, NSArray) | ERXEOControlUtilities.localInstancesOfObjects(EOEditingContext, NSArray) |
| ERXUtilities.sharedObjectWithFetchSpec(String, String) | ERXEOControlUtilities.sharedObjectWithFetchSpec(String, String) |
| ERXUtilities.sharedObjectWithPrimaryKey(Object, String) | ERXEOControlUtilities.sharedObjectWithPrimaryKey(String, Object) |
| ERXUtilities.primaryKeyDictionaryForEntity(EOEditingContext, String) | ERXEOAccessUtilities.primaryKeyDictionaryForEntity(EOEditingContext, String) |
| ERXUtilities.makeEditableSharedEntityNamed(String) | ERXEOAccessUtilities.makeEditableSharedEntityNamed(String) |
| ERXUtilities.dataSourceForArray(NSArray) | ERXEOControlUtilities.dataSourceForArray(NSArray) |
| ERXUtilities.intersectingElements(NSArray, NSArray) | ERXArrayUtilities.intersectingElements(NSArray, NSArray) |
| ERXUtilities.allSubEntitiesForEntity(EOEntity, boolean) | ERXEOAccessUtilities.allSubEntitiesForEntity(EOEntity, boolean) |
| ERXUtilities.rootParentEntityForEntity(EOEntity) | ERXEOAccessUtilities.rootEntityForEntity(EOEntity) |
| ERXUtilities.gregorianDateFormatterForJavaDate() | ERXTimestampUtilities#gregorianDateFormatterForJavaDate() |
| ERXUtilities.setFromArray(NSArray) | ERXSetUtilities.setFromArray(NSArray) |
| ERXUtilities.sortSelectorWithKey(String) | ERXArrayUtilities.sortSelectorWithKey(String) |
| ERXValueUtilities.booleanValueForBindingOnComponentWithDefault(String, WOComponent, boolean) | ERXComponentUtilities.booleanValueForBinding(WOComponent, String, boolean) |
| ERXJDBCUtilities.executeUpdateScriptIgnoringErrors(EOAdaptorChannel, String) | ERXJDBCUtilities.executeUpdateScript(EOAdaptorChannel, String, boolean) |
| ERXPartial.awakeFromInsertion(EOEditingContext) | ERXPartial.init(EOEditingContext) |
| ERXChainedQualifierUtils.not(EOQualifier) | ERXQ.not(EOQualifier) |
| ERXStatisticsStore.activeSession() | ERXStatisticsStore.activeSessions() |
| ERXValidationFactory.setDelimiter(String) | ERXValidationFactory.setTemplateDelimiter(String) |
| ERMailDeliveryComponentBased.setWOComponentContent(WOComponent) | ERMailDeliveryComponentBased.setComponent(WOComponent) |
| ERIndex.findHits(Query) | - |
| ERIndex.findTerms(Query) | - |
| ERIndex.findTermStrings(Query) | - |
| ERXRestFormat.JSON | ERXRestFormat.json() |
| ERXRestFormat.JS | - |
| ERXRestFormat.PLIST | ERXRestFormat.plist() |
| ERXRestFormat.RAILS | - |
| ERXRestFormat.XML | ERXRestFormat.xml() |
| ERXRestFormat.HTML | ERXRestFormat.html() |
| ERXRestFormat.GIANDUIA_JSON | - |
| ERXRestFormat.GIANDUIA_PERSISTENT_STORE | - |
| ERXRestFormat.SPROUTCORE | - |
| ERXXmlRestParser.parseRestRequest(WORequest, ERXRestFormat.Delegate, ERXRestContext) | - |
| ERXXmlRestParser.parseRestRequest(String, ERXRestFormat.Delegate, ERXRestContext) | - |
| InstantMessengerAdaptor.instantMessenger() | InstantMessengerAdaptor.defaultInstantMessenger() |
| NSMutableArray.replaceObjectAtIndex(int, Object) | NSMutableArray.replaceObjectAtIndex(Object, int) |

### Removed Classes

| removed class | replacement class |
| --- | --- |
| ERDConfigurationAssignment | ERDDefaultConfigurationNameAssignment |
| ERDDefaultCancelCreationMessageAssignment | ERDLocalizedAssignment |
| ERDDefaultEntityNameAssignment | ERDDefaultModelAssignment or ERDDefaultDisplayNameAssignment |
| ERDDefaultPropertyNameAssignment | ERDDefaultDisplayNameAssignment |
| ERDDefaultsAssignment | ERDDefaultModelAssignment |
| ERD2WDisplayYesNo | ERD2WCustomDisplayBoolean with the *choicesNames* D2W-key instead
| ERD2WEditAllowRestrict | ERD2WCustomDisplayBoolean with the *choicesNames* D2W-key instead
| ERD2WEditFlag | ERD2WCustomDisplayBoolean with the *choicesNames* D2W-key instead
| ERD2WEditYesNo | ERD2WCustomDisplayBoolean with the *choicesNames* D2W-key instead
| ERD2WDisplayDictionary | ERD2WDisplayPreformattedString |
| ERDDHTMLComponent | ERDEditHTML |
| ERD2WQueryPageWithFetchSpecification | ERD2WQueryPage |
| ERDQuestionPage | subclasses of ERD2WMessagePage |
| ERDRecoverableErrorPage | subclasses of ERD2WMessagePage |
| ERXPatternLayout | ERXPatternLayout in different package |
| ERXWOContext54 | ERXWOContext |
| ERXWOServletContext54 | ERXWOServletContext |
| ERXBooleanPopUpButton | ERXBooleanSelector with binding *uiMode="popup"* |
| ERXDHTMLComponent | ERDEditHTML |
| ERXDynamicURL | WODynamicURL |
| ERXWOFileUpload | WOFileUpload |
| ERXWOText | ERXPatcher.DynamicElementsPatches.Text |
| ERXAbstractTask | ERXTask |
| ERXRecursiveBatchFetching | ERXBatchFetchUtilities |
| ERXTolerantSaver | ERXEC |
| ERXEOToManyQualifier | ERXToManyQualifier |
| ERXArrayUtilities.filteredArrayWithFetchSpecificationNamedEntityNamedBindings(NSArray, String, String, NSDictionary) | ERXArrayUtilities.filteredArrayWithEntityFetchSpecification(NSArray, String, String, NSDictionary) |
| ERXArrayUtilities.filteredArrayWithFetchSpecificationNamedEntityNamed(NSArray, String, String) | ERXArrayUtilities.filteredArrayWithEntityFetchSpecification(NSArray, String, String, NSDictionary) |
| ModelVersion | ERXModelVersion |
| WOHelperFunctionHTMLTemplateParser | - |

### Removed Interfaces

| removed interface | replacement interface |
| --- | --- |
| ERXExecutionStateTransition | IERXExecutionStateTransition |
| ERXTaskPercentComplete | IERXPercentComplete |
| ERXStatusInterface | IERXStatus |

### Changed property keys

| old | new |
| --- | --- |
| er.extensions.ERXApplication.useEditingContextUnlocker | er.extensions.ERXEC.useUnlocker |
| er.extensions.ERXApplication.traceOpenEditingContextLocks | er.extensions.ERXEC.traceOpenLocks |

### Additional Notes

* The ERCMail classes are moving from `er.corebusinesslogic` to the `er.ercmail` package.
* constructors `NSArray((List)null)` and `NSArray((Collection)null)` do not throw NPE anymore and have same behavior as `NSArray((NSArray)null)` now