# 5.2.6

On March 30th 2026 *fo-dicom* 5.2.6 was officially released.

This release contains the following bugfixes:
* Fix FrameGeometry initialization to handle empty position and orientation arrays (#2067)
* Set OverlayBitsPosition to value 0 as defined in dicom standard when transforming an overlay (#2087)

This release contains the following changes:
* Add Icon Image Sequence generation for DICOMDIR with IIconGenerator interface (#654)
* Strong Name fo-dicom.Imaging.ImageSharp and fo-dicom.Imaging.ImageSharp.NetStandard projects
* Close the tcpClient in case an exception happens within DicomServer (#1991)

There are **no breaking changes** from version 5.2.5 to version 5.2.6

# 5.2.5

On November 16th 2025 *fo-dicom* 5.2.5 was officially released.

This release contains the following bugfixes:
* Fix issue where creating an instance of ImageData when Pixel Spacing DICOM tags are present but empty causes an exception (#2043)

This release contains the following changes:
* Add INetoworkMetricsCollector, that is invoked by DicomService, to optionally collect metrics (#2039)
* Add support for constructing ImageData/VolumeData from multi-frame datasets (#2015)
* Added some private tags to dictionary (#2027)
* Rework disposing and cleanup of finished DICOM Clients in DicomServer (#2046)
* new interface IAsyncDicomService where OnConnectionClosedAsync and OnAbortAsync are invoked (#2056)

There are **no breaking changes** from version 5.2.4 to version 5.2.5

# 5.2.4

On October 3rd 2025 *fo-dicom* 5.2.4 was officially released.

This release contains the following bugfixes:
* Fix issue where DicomFile.Clone did not do a deep-clone (#2025)
* Fix the reference to a wrong package of System.Text.Encoding.CodePages (#2021)

This release contains the following changes:
* update to DICOM standard 2025d

There are **no breaking changes** from version 5.2.3 to version 5.2.4

# 5.2.3

On September 18th 2025 *fo-dicom* 5.2.3 was officially released.

This release contains the following bugfixes:
* Fix issue where rescale slope/intercept were used from dataset in case a Modality LUT Sequence is present (#1986)
* Fix applying the sign to the minutes part of DatetimeOffsetFromUTC correctly (#1988)
* Fix issue where all DicomMatchRules would not match any value (#2010)
* Fix small memory leak in DicomServer (#2009)

This release contains the following changes:
* update to DICOM standard 2025c
* Add Milliseconds to result in DicomDataset.GetDateTime (#1967)
* Add convenience function to open and save in DicomStructuredReport (#1968)
* FO-DICOM.Tests target net9.0 instead of net6.0
* Add new functions TryGetDateTime and TryGetDateTimeOffset in DicomDataset (#1988)
* allow rendering of images with empty rescale information (#1975)
* Prevent stack overflow in DicomDirectory by changing recursive to iterative method (#1977)
* Only accept even groups as Overlay Plane Module (#1994)
* Connect Options pattern with IConfiguration in setup (#1940)
* Possibility to specify port number 0 when creating a DicomServer to let the OS assign an available port, following standard socket API behavior. (#1990)

There are the following **breaking changes** from version 5.2.2 to version 5.2.3
- IDicomClientFactory does not have the parameters IOptions<DicomClientOption> and IOptions<DicomServiceOption> any more. (#1977)

# 5.2.2

On April 22nd 2025 *fo-dicom* 5.2.2 was officially released.

This release contains the following changes:
* Update to DICOM Standard 2025b
* Render images with window width < 1, but apply LINEAR_EXACT on rendering. (#1905)
* Use current version of fo-dicom.Codecs in tests and DicomDump supporting Windows arm64 builds
* New package fo-dicom.Imaging.SkiaSharp (#1956)
* Send Command and Data in separate PDUs via network (#1960)
* Successfully opening an invalid file that contains some delimiter items at the end of the file (#1958)

There are **no breaking changes** from version 5.2.1 to version 5.2.2

# 5.2.1

On March 13th 2025 *fo-dicom* 5.2.1 was officially released.

This release contains the following bugfixes:
* Fixed regression in parser where group length of VR UN was parsed wrong (#1941)

This release contains the following changes:
* Update to DICOM Standard 2025a
* UseFellowOakDicom registers the default services only if there are not yet some services registered (#1929)

There are **no breaking changes** from version 5.2.0 to version 5.2.1


# 5.2.0

On February 3rd 2025 *fo-dicom* 5.2.0 was officially released.

This release contains the following bugfixes:
* Fix bug where VOI LUT Function with empty value caused a crash (#1891)
* Fixed bug, where milliseconds have been cut away when adding a Datetime to a DicomDataset (#1719)
* Fix parsing of invalid DICOM files, that contain "," as decimal separator in DS values (#1296)
* Fix parsing files from stream created by HttpClient (#1698)

This release contains the following changes:
* Update to DICOM Standard 2024d
* Add ConnectionTimeout to ClientConnectionOptions (#1784)
* Refactor the parser to make it better maintainable
* The optional AffectedSopInstanceUID is added to the CStoreResponse by default. (#1390)
* DicomDataset.AddOrUpdate also allows passing DicomSequence as argument type (#1664)
* Enable reading DICOMDIR files where the offsets are not correctly but at cleast close (#1927)

There are the following **breaking changes** from version 5.1.5 to version 5.2.0
- the IByteSource interface has changed
- DicomElement.ValueRepresentation.ValidateString() now throws a DicomValidationException if a null value is passed (#1590)

# 5.1.5

On October 27th 2024 *fo-dicom* 5.1.5 was officially released.

This release contains the following bugfixes:
* Fix regression which caused an exception if writing with an empty SpecificCharacterSet tag (#1879)
* Fix issue where DicomDataset.FunctionalGroupValues throws IndexOutOfBounds in case of an empty SharedFunctionalGroupSequence (#1884)

There are **no breaking changes** from version 5.1.4 to version 5.1.5

# 5.1.4

On October 27th 2024 *fo-dicom* 5.1.4 was officially released.

This release contains the following bugfixes:
* Fix issue where the main TCP listener loop could be blocked by frozen TLS handshakes (#1766)
* Fix issue with retrieving correct VR when the DICOM element's length is a blank character (e.g., 0x200A) by modifying the empty string check to specifically handle 0x2020 (#1847)
* Fix bug where under some circumstances (transcode a 8 bit image with odd row or column length from explicit to implicit TS) a odd length pixeldata is written (#1403)
* Fix bug where DicomDataset.GetDicomTag thew an exception if the private tag does not exist in dataset (#1840)
* Fix rendering of EnhancedMR or EnhancedCT images, that contain any invalid value in any item within the Functional Groups (#1862)

This release contains the following changes:
* Update to DICOM Standard 2024d
* Add support for saving new strings with multi-valued Specific Character Set (#1789)
* Throw a meaningful and explaining JsonException when trying to serialize not supported fragmented data (#1792)
* FO-DICOM.Tests target net8.0-windows instead of net7.0-windows

There are **no breaking changes** from version 5.1.3 to version 5.1.4

# 5.1.3

On June 27th 2024 *fo-dicom* 5.1.3 was officially released.

This release contains the following bugfixes:
* Fix rendering of files with photometric interpretation YBR_RCT or YBR_ICT (#1734)
* Fix rendering multiframe image when several frames are rendered in parallel
* Fix rendering of compressed data where the photometric interpretation changed while decompressing data.
* Fix performance regression in DicomServer (#1776)
* Fix bug where reading parallel from the a stream file returned wrong data (#1653)
* Fix rendering of images with 1 bit stored, where the image does not povide windowing values (#1432)
* Fix issue that applying FallbackEncoding was not working when SpecificCharacterSet tag is missing (#1159)
* Fix race condition in GenericGrayscalePipeline that could trigger a NullReferenceException (#1759)

This release contains the following changes:
* Update to DICOM Standard 2024c
* Added core support for HTJ2K-based transfer syntaxes (not actual codec) (#1687)
* Reduce the memory impact of the DicomDatasetComparer. By a static property DicomDataset.CompareInstancesByContent the usage of DicomDatasetComparer in DicomDataset.Equals can be disabled globally. (#1807)
* Add support for parsing DICOM files where the pixel data is not properly closed with a SequenceDelimitationItem (#1339)
* Update Dicom json converter to handle Infinity values for FL and FD VRs (#1725)
* Add support for rendering multiframe DICOM files where last fragment is 0 bytes (#1586)
* Use information from Functional Group Sequences when rendering EnhancedCT, EnhancedMR or BTO objects
* DicomImage can cache decompressed pixel data, render-LUT or rendered image.
* New properties CacheMode and AutoAplyLUTToAllFrames in DicomImage.
* Apply FallbackEncoding of DicomServices to the DicomDatasets that are sent through this DicomService (#1642)
* Add resiliency against WindowCenter or WindowWidth containing gibberish (#1756)
* Ignore overlay data that is too small (#1728)
* Allow leading zeros in DS values (#1793)
* Correctly handle gb2312 (ISO 2022 IR 58) character encoding (#1805)

There are **the following breaking changes** from version 5.1.2 to version 5.1.3
* Calculation of VOI LUT function LINEAR_EXACT changed as defined since DICOM Standard 2019d

# 5.1.2

On December 21st 2023 *fo-dicom* 5.1.2 was officially released.

This release contains the following bugfixes:
* Fix issue where extracting a string from a DICOM dataset could return null if the tag was present but empty
* Fix issue where stopping a DICOM server left the unused services cleanup task running (#1562)
* Fix incorrect values returned from `DicomEncoding.GetCharset()` (#1624)
* Fix issue where reading a DICOM file with large pixel data (> 2 GB) did not work (#1453)
* Fix issue where a DICOM server could stop accepting incoming connections if MaxClientsAllowed is configured and one or more connections never close (#1468)(#1670)
* Fix issue where a DICOM server could leak memory when one or more connections never close (#1594)
* Fix the issue of 'DicomAttribute not generated in XML when element is of type DicomFragmentSequence'
* Fix issue with missing known DicomTransferSyntax from static DicomTransferSyntax.Entries dictionary (#1644)

This release contains the following changes:
* Update to DICOM Standard 2023e
* fo-dicom.Imaging.Desktop supports net6.0-windows and net7.0-windows targets (#1318)
* Added private tags mentioned in RayStation 11A DICOM Conformance Statement (#1612)
* Extension methods `DicomDataset.WriteToLog` and `DicomFile.WriteToLog` now also accept a `Microsoft.Extensions.Logging.ILogger`
* Optimize the common case of adding a single `DicomItem` to a `DicomDataset` by adding an overload `DicomDataset.Add(DicomItem item)` (#1604)
* Immediately throw an exception if DICOM server synchronously fails to start (#1562)
* Add the possibility to configure TCP buffer sizes (#1564)
* Tolerate `Specific Character Set` values misspelled as "ISO-IR ###" additionally to "ISO IR ###"
* Prevent adding duplicate presentation contexts to an association request (#1596)
* Improve robustness of DicomService when presented with HTTP requests. Fail early if the PDU type is not recognized (#1678)
* Added IEquatable implementation and equality operators for DicomDataset class

There are **the following breaking changes** from version 5.1.1 to version 5.1.2
* Configuration of `MaxClientsAllowed` must now be done via the `configure` parameter of `IDicomServerFactory.Create(..)` instead of using the `Options` property of a `DicomServer`.
* `IServiceCollection.AddDicomServer(Action<DicomServiceOptions> configure)` was changed to `IServiceCollection.AddDicomServer(Action<DicomServerOptions> configure)`

# 5.1.0

On May 21st 2023 *fo-dicom* 5.1.0 was officially released.

This release contains the following bugfixes:
* Fix Truncating UIDs during Dimse and PDU logging (#1505)
* Fix reading of DICOM files with extra tags in File Meta Information (#1376)
* Fix sending more DICOM requests over an existing association where a request previously timed out (#1396)
* Fix race-condition where Dicom clients could be accepted for connection before the server was fully configured (#1398)
* Fix overwriting of Lossy Compression ratio tag (#1400)
* Fix DicomJsonConverter deserialization to handle invalid private creator item (#1445)
* Fix rendering of XA/XRF images that include a modality LUT sequence (#1442)
* Fix incorrect conversion of some decimal strings (#1454)
* Fix reading of Confidentiality Profile Attributes from standard (led to missing Clean Graphics option) (#1212)
* Fix incorrect JSON conversion of inline binaries (#1487)
* Fix GetDateTimeOffset with default offset from date/time (#1511)
* Fix even length in pixel data by adding payload (#1019)
* Fix JsonDicomConverter number serialization mode 'PreferablyAsNumber' to handle integers greater than int.MaxValue or lesser than int.MinValue (#1521)
* Fixed missing logging of RemoteHost and RemoteIP in SCU (#1518)
* Fix handling of negative overlay origin (#1559)

This release contains the following changes:
* Support using client certificates for Tls connections.
* New interfaces ITlsAcceptor and ITlsInitiator give more freedom in handling Tls connections.
* Cache file length in FileByteSource to improve parse speed (#1493)
* Improve throughput of DicomClient when more requests are added mid-flight (#1396)
* Improve performance and reduce memory usage when opening DICOM files (#1414)
* Disabled dataset validation on `DicomFile.Clone()` (#1465)
* Added support for DICOM supplement 225, Multi-Fragment video transfer syntax (#1469)
* Added support for rendering native icon image stored within encapsulated sop instance (#1483)
* Added property to omit adding the default Implicit VR Little Endian transfer syntax for CStoreRequest (#1475)
* Use CommunityToolkit.HighPerformance (#1473)
* Added private tags from Varian official DICOM Conformance Statements (#1556)
* Add better logging for inbound connections (#1561)
* Added User Identity Negotiation support (#1110)

There are **the following breaking changes** from version 5.0.3 to version 5.1.0
* Switch to Microsoft.Extensions.Logging, replacing FellowOakDicom.Log.ILogger and FellowOakDicom.Log.ILogManager. These are old interfaces are still supported, but they are now marked as obsolete
* Updated DICOM Dictionary to 2023b. Several DicomTag constant names changed to singular name from plural form
* DicomServer factories methods take an instance of ITlsAcceptor instead of a certificate name in case of Tls connection.
* A exception is thrown when a private dicom tag is added without explicit VR (#1462)


# 5.0.3

On May 23rd 2022 *fo-dicom* 5.0.3 was officially released.

This release contains the following bugfixes:
* Fixed bug where anonymization threw an exception if a DicomTag of VR UI contained no value (#1308)
* Catch exception in logmessage, to avoid making the application crash because of logging (#1288)
* Fixed StreamByteBuffer to read an internally buffered stream completely (#1313)
* Fixed bug where disposal of DicomService could throw an exception if the buffered write stream still had content (#1319)
* Fix VR's SV and UV VR Length field (#1386)

This release contains the following changes:
* Update to DICOM Standard 2022b
* Added option `numberSerializationMode` to `JsonDicomConverter` that allows different modes for serializing DS/IS/UV/SV DICOM items, including handling of invalid values (#1354 & #1362)
* Added an extension to get a DateTimeOffset respecting the timezone info in the dataset (#1310)
* Optimize performance and reduce memory allocations in network layer (#1291)
* Add new API for expert DICOM client connections/associations. This new API gives full control over the connection, association and requests when sending DICOM requests (#1144)
* Rewrite "DicomClient" based on the new advanced API. The state based implementation is gone. The public API has remained the same. (#1144)
* Ignore empty VOI LUT and Modality LUT Sequence (#1369)
* Validate calling AE and called AE length when creating a DicomClient (#1323)
* Improve handling of WSI creation: faster offset table calucation and a naming of temp files to allow more than 64.000.
* DicomAnonymizer private fields and methods changed to protected so they can be used in subclasses, made instance methods virtual so they can be overridden in subclasses

There are **the following breaking changes** from version 5.0.2 to version 5.0.3
* Subclasses of DicomService will have to pass an instance of DicomServiceDependencies along to the DicomService base constructor. This replaces the old LogManager / NetworkManager / TranscoderManager dependencies. (#1291)
* Subclasses of DicomServer will have to pass an instance of DicomServerDependencies along to the DicomServer base constructor. This replaces the old NetworkManager / LogManager dependencies. (#1291)
* DicomClient no longer has a NetworkManager, LogManager or TranscoderManager, these are to be configured via dependency injection. (#1144)


# 5.0.2

On January 10th 2022 *fo-dicom* 5.0.2 was officially released.

This release contains the following bugfixes:
* Fix issue where opening a DICOM file from a stream writes too much data when saving it again (#1264).
* Fix issue where sending a deflated DICOM file via C-STORE was sent inflated, causing errors (#1283) 

This release contains the following changes:
* Update to DICOM Standard 2021e
* Add possibility to read from streams without `Seek` like `BrowserFileStream` (#1218)
* New method to convert an array of DicomDatasets into a json string (#1271)
* Improved bilinear interpolation when rendering scaled images
* Optimize performance and reduce memory allocations in network layer (#1267 and #1273)
* Enhance Association Request Timeout (#1284)
* Target encoding is not appied to texts that are not intended to be encoded. (#1301)

There are **no breaking changes** from version 5.0.1 to version 5.0.2


# 5.0.1

On November 11th 2021 *fo-dicom* 5.0.1 was officially released.

This release contains the following bugfixes:
* Fix the exception that was thrown when rendering a single color image.
* Fix a serialization issue by preventing DicomJsonConverter from consuming root end object token (#1251)
* Fixed the bug where a incorrect Source PDU Field was sent in Association Abort Request (#984)

This release contains the following changes:
* Drastically reduce memory consumption when saving a DICOM file
* Add missing handling of UV, SV and OV in DicomDatasetReaderObserver.OnElement
* It is now not possible to add a DICOM element with invalid group ID to DICOM meta information (#750)
* XML documentation is now included in nuget package
* Files bigger than 2GB can now be processed (#1148)

There are **breaking changes** from version 5.0.0 to version 5.0.1.
* `DicomFile.Open` now throws a `DicomFileException` if the file size is less than 132 bytes, previously it returned `null`. (#641)



# 5.0.0

On September 13th 2021 *fo-dicom* 5.0.0 was officially released.

This release contains many structural and internal changes compared to version 4. Therefore there is a separate wiki-page to list the changes and breaking changes: [Upgrade from version 4 to 5](https://github.com/fo-dicom/fo-dicom/wiki/Upgrade-from-version-4-to-version-5).


# 4.0.8

On September 10th 2021 *fo-dicom* 4.0.8 was officially released.

This release contains the following bugfixes:
* Fixed bug where no DICOM charset was found for GB18030 in .NET Core (#1125)
* Fixed bug where validatein failed incorrectly for VR Type DS (#1141)
* Fixed bug where timeout detection stopped DicomClient prematurely.
* Fixed bug where parsing of datasets with a final SequenceDelimiterItem at the end failed (#1157)
* Fixed bug where DicomDirectory threw exception on calling the constructor with no parameters (#1176)
* Fixed bug where anonymizer did not parse the items contained in sequences (#1202)

This release contains the following changes:
* Adds some missing properties to IDicomClient interface (#1171)
* FrameGeometry is enhanced so that it also works for DX, CR or MG images. (#1138)

There is the following **breaking change** from version 4.0.7 to version 4.0.8:

* The generated definitions are updated to DICOM Standard 2021b. Now Nema also provides Keywords for the UIDs, these are used in order to be in sync with the DICOM standard. Because of that, some UID keywords have changed.


# 4.0.7

On November 1st 2020 *fo-dicom* 4.0.7 was officially released.

This release contains the following bugfixes:
* Fixed bug where PixelSpacing was read wrong in FrameGeometry class.
* Fixed bug where valid string decimals threw DicomValidationException.
* Fixed bug where Storege Commitment Push Model SOP Class was mapped to a wrong DicomStorageCategory.
* Fixed bug where opening deflated dicom file was extremly slow.
* Fixed bug where handling of MaximumPDULength of DicomClient was not handled correctly.
* Fixed bug where caching of pixel data in a multiframe DicomImage returned the wrong data when rendering the same image multithreaded.
* Fixed bug where special characters in association request crashed DicomServer.
* Fixed bug of IPv6 issue in DesktopNetworkStream.
* Fixed bug where DS VR type value ending with \0 failed to serialize in JsonDicomConverter.
* Fixed bug where deflated dicom files that contained sequences could not be opened correctly.

This release contains the following changes:
* Date (DA) and DateTime (DT) tags now support range validation.
* Optimize DicomTag.GetHashCode and improve performance.
* Allow disabling validation in JsonDicomConverter.

There are **no breaking changes** from version 4.0.6 to version 4.0.7.

# 4.0.6

On August 06th 2020 *fo-dicom* 4.0.6 was officially released.

This release contains the following bugfixes:

- Fixed bug where DICOM tag conversion for private tags for element numbers xxff was not possible.
- Fixed bug where deserialization in JsonDicomConverter for NaN value in VR=FL did not work.
- Fixed bug where an IOException was thrown when reading/sending files bigger than 2GB.
- Fixed bug where DicomValidator complained about ESC character in LO.
- Fixed bug where DicomValidation for UI complained when adding an existing file to DicomDirectory.
- Fixed bug where an exception occurred in indexer of VOISequenceLUT Class.
- Fixed bug where the DicomClient got stuck when any Exception (except IOException) occurs while sending a PDU over the network.
- Fixed bug where the size of uncompressed YBR_FULL_422 images is calculated wrong.

This release contains the following changes:

- The original TransferSyntax is now always sent as separate PresentationContext, so that it can be choosen more often over the default ImplicitVRLittleEndian.
- New interface IDicomNEventReportRequestProvider for DicomServer. This is necessary to handle synchronous storage commitment on server.
- Update to DICOM Standard 2020b.
- A handler for N-Event requests in DicomClient, which is required to implement synchronous storage commitment.

There are **no breaking changes** from version 4.0.5 to version 4.0.6.

# 4.0.5

On May 18th 2020 *fo-dicom* 4.0.5 was officially released.

This release contains the following bugfixes:

* Fixed bug where DicomTags of ValueRepresentation LT have not been validated.
* Fixed bug where unawaited task threw unhandled exception, that where caught in finalizer thread when stopping Dicom Server.
* Fixed bug where dependency of fo-dicom.ImageSharp nuget package was wrong.
* Fixed bug where reading of SQ of length 0 froze.
* Fixed bug where DicomDictionary accessor thew exception on unknown keyword instead of returning null.
* Fixed bug where comparing instance of class DicomStatus with null returned wrong value.
* Fixed bug where overlay origin was not set correctly.
* Fixed bug where encoding was missing JsonDicomConverter on LO, SH and PN.

There are no **breaking changes** from version 4.0.4 to version 4.0.5.

# 4.0.4

On January 17th 2020 *fo-dicom* 4.0.4 was officially released

The list of changes and bugfixes contain the following:

* Asynchronous counterparts to IDicomCEchoProvider, IDicomCFindProvider, IDicomCStoreProvider, IDicomCMoveProvider, IDicomCGetProvider and IDicomNServiceProvider
* Disable validation when cloning/copying existing DicomDatasets. Exceptions has been thrown when anonymizing files that contain invalid content.
* Fixed bug that FileReadOption.SkipLargeTags caused that only parts of a FragmentSequece have been read, which then lead to further errors. Now the whole FragmentSequence is skipped if only one part of this sequence is skipped.
* Implementation of IImage with ImageSharp, which is pure managed and can be used on any operation system.
* Fixed bug where DicomDataset.TryGetString throws if the element is an empty number-based element.
* Fixed bug where VOI LUT was not applied correctly
* Fixed bug that exception was thrown when cloning to Jpeg Process2_4 when parameters are set to null.
* Some continuations in the new DicomClient were not properly marked with ConfigureAwait, which could cause trouble. And prevent SSL handshake freeze from blocking the TCP listener.

The complete list of changes can be found [here](https://github.com/fo-dicom/fo-dicom/blob/development/ChangeLog.md#v404-1172020)

There are no **breaking changes** from version 4.0.3 to version 4.0.4.


# 4.0.3

On September 21st, 2019 *fo-dicom* 4.0.3 was officially released.

The list of changes and bugfixex contain the following:

* Fix bug when opening a file with FileReadOption.SkipLargeTags.
* Fix bug that images are broken when transcoding to JpegProces14.
* Add the ability to enforce a maximum number of DICOM requests per association to the new DICOM client.
* Add AutoValidate property also to DicomDirectory class. And new global static property DicomValidation.PerformValidation to turn off validation for every DicomDataset.
* Add support for timeout detection on DICOM requests. Events on Requests and DicomClient are thrown in case of timeout.
* New Option MaxPDULength in DicomServiceOption.
* Rewrite SOP class extended negotiation support.

The complete list of changes can be found [here](https://github.com/fo-dicom/fo-dicom/blob/development/ChangeLog.md#v403-9212019)

There are no **breaking changes** from version 4.0.2 to version 4.0.3.


# 4.0.2

On July 30th, 2019 *fo-dicom* 4.0.2 was officially released.

The list of changes and bugfixex contain the following:

* A completely new DicomClient, under the namespace Dicom.Network.Client.DicomClient (beware of confusion with Dicom.Network.DicomClient!) 
Redesigned architecture using state pattern, completely async from the very start, full and graceful cancellation support using CancellationToken, one DicomClient instance per DICOM server, 
more hooks to react to the various states a DicomClient goes through. (e.g. when connecting, when lingering the association, etc.)
* Add pure managed JpegLosses Decoder to DICOM.NetCore project.
* Be more prudent when releasing association after the linger timeout.
* Added Modality LUT Sequence and VOI LUT Sequence functionality when generating a DICOM Image.
* Enable secure DICOM Tls 1.0, 1.1 and 1.2.
* Set text encoding of Json to UTF-8, as defined in dicom standard F.2.
* Fix bug when LUT was interpreted wrong for PALETTE COLOR images.
* Fix bug so that the DicomClient waits for release of previous association before it opens a new one.
* Fix bug when adding datasets to a DicomDirectory where some patientNames have trailing ^, then they were not recognized as one patient
* Fix bug that linear windowing was wrong in corner cases.
* Fix bug so that now Photometric Interpretation is updated on Transfer Syntax changes.
* Fix bug that DicomOverlayData OriginX and OriginY were swapped.
* Fix bug on handling Json deserializing of empty values.

The complete list of changes can be found [here](https://github.com/fo-dicom/fo-dicom/blob/development/ChangeLog.md#v402-7302019)

There is only one **breaking changes** from version 4.0.1 to version 4.0.2:

* The content is validated when adding DICOM elements to DicomDataset. This validation is skipped when reading files or receiving data via network. It can be disabled by setting a property of the DicomDataset before adding content.


# 4.0.1

On March 13th, 2019 *fo-dicom* 4.0.1 was officially released.

The list of changes and bugfixex contain the following:

* Internally use Long instead of Int as offset when reading large files
* DicomDirectory.AddFile returns a reference to the newly added patient-, study-, series- and instance-Record.
* Add option to DicomFile.Open as parameter how to deal with large tags.
* PixelData.GetMinMax now has 2 overloads, one that takes padding into account and one wihtout the padding parameter.
* Fix detecting default windowing if a dataset contains several windows configurations.
* Fix bug when rendering an image in .net core when it is both flipped in x and y direction.
* Add property DicomUID.IsVolumeStorage.
* Allow handling of custom Transfer Syntax.
* Methods and classes for calculating image geometry like localizer lines are added.
* Some fixes about network connection and socket handling after client connection.

The complete list of changes can be found [here](https://github.com/fo-dicom/fo-dicom/blob/4.0/ChangeLog.md#v401-3132019)

There are only few **breaking changes** from version 4.0.0 to version 4.0.1:

* DicomUIDGenerator.GenerateDerivedFromUUID converted Guids incorrectly to the DICOM "2.25." + UUID format. This format is now default when generating new UIDs.
* In class DicomDataset the methods TryGetValue, TryGetValues and TryGetSingleValue now return false instead of throwing exceptions.
* DicomDataset.GetValues on empty element now returns an array with zero elements instead of throwing an exception.


# 4.0.0

On September 24th, 2018 *fo-dicom* 4.0.0 was officially released.

The list of changes and bugfixes contain the following:

* Demonstrate and fix error in RLELossless Transfer Syntax Codec
* DicomReader: Prevent premature exit from privateBadSequence when private sequence contains sub-sequence
* fix: Saving a file with deflated transfer syntax occasionally fails
* Anonymizer not removing Sequences (#610 #611)
* Subclassing DicomServer
* Support CP-1066
* DicomDataset.Add and .AddOrUpdate overloads with Encoding parameter
* DicomServer to listen on IPv6 socket
* fix: DicomAnonymizer ignores the PatientName and PatientID in the SecurityProfile and blank DicomDate/DicomDateTime to DateTime.MinValue instead of empty value
* ReceivingApplicationEntityTitle and SendingApplicationEntityTitle omitted during Save
* Handle fragmented OW pixel data when creating EncapsulatedPixelData for new pixel data
* DicomImage is now thread safe
* fix: DicomUIDGenerator.Generate UID Collisions (Non-unique UIDs)
* Correct interpolation of rescaled overlay graphics 
* fix: DicomClient proposes wrong presentation context in .NET core with codec that does not support 16 bit encoding
* fix: JsonDicomConverter.ParseTag is very slow for keyword lookups (#533 #531)
* fix: DicomDictionary.GetEnumerator() is very slow (#532 #534)
* DicomPixelData.BitsAllocated setter removed
* fix: DicomClient.SendAsync will never return when certain non-transient exceptions are thrown
* Added Maximum Clients Allowed to restrict connection to SCP
* Updated JPEG-LS to latest CharLS commit
* Support for up to 16 bit JPEG 2000 codecs on Android, iOS, Mono and .NET Core
* Added missing encodings for .NET Core
* Update to latest DICOM Standard 2018b
* fix: Call to DicomServer.Stop does not remove all clients
* Provide System.Drawing.Bitmap support for image rendering with .NET Core
* Added optional parameter for use in extended DicomService
* Consistently asynchronous networking API
* Pass through unsupported user data during PDU parsing
* Online and NuGet packages API documentation
* Fix StackOverflowException in Vector3D multiplication

The complete list of changes can be found [here](https://github.com/fo-dicom/fo-dicom/blob/4.0/ChangeLog.md#v400-9242018)

There are some **breaking changes** from version 3.0.2 to version 4.0.0. The most remarkable are the following:

* The clas and interfaces DicomService, IDicomServiceProvider, IDicomCStoreProvider, IDicomCEchoProvider now are asynchronous, so the interfaces require to implement *async* methods now.
* The method DicomDataset.Get behaves very different depending on parameters and types what lead to lot of confisuion. So this is now marked as obsolete and instead there are several methods GetSingleValue, GetValues, GetSequence etc. See [here](https://github.com/fo-dicom/fo-dicom/wiki/Getting-data#new-getvalue-methods-in-dicomdataset)
* DicomClient.WaitForAssociation is deprecated, there are now association events provided instead.

# 3.0.2

On April 21, 2017 *fo-dicom* 3.0.2 was officially released.

3.0.2 is a bug fix release containing e.g. the following fixes and enhancements:

* Improved memory consumption in DICOM server
* Improved exception handling in DICOM server
* DICOM client will not try to send if connection is closed
* Fixes in message handling
* DICOMDIR creation can handle anonymized files
* Improvements in JSON serialization of private tags
* Corrections in rendering of YBR_FULL_422 and YBR_PARTIAL_422 images

The complete list of changes can be found [here](https://github.com/fo-dicom/fo-dicom/blob/3.0/ChangeLog.md#v302-4212017).

# 3.0.1

On March 5, 2017, *fo-dicom* 3.0.1 was officially released!

3.0.1 is a pure bug fix release, with the following fixes:

* YBR_FULL, YBR_FULL_422 and YBR_PARTIAL_422 JPEG encoded images are now correctly decoded, and
* Building *fo-dicom* based *Universal Windows Platform* applications with .NET Native tool chain is now enabled, making it possible to upload *fo-dicom* UWP applications to the Windows Store.

# 3.0.0

On February 15, 2017, *fo-dicom* version 3.0.0 was officially released!

It has been a year in the making, and contains quite a lot of platform support, added functionality and bug fixes:

* Available on .NET Framework 4.5.2 and higher, .NET Core (.NET Standard 1.3 and higher), Universal Windows Platform, Xamarin iOS, Xamarin Android, Mono and Unity
* Portable core class library enables cross-platform development e.g. for Xamarin Forms
* Updated to support DICOM standard 2016e, including support for new value representation OL (Other Long)
* Support for Deflated Little Endian Transfer Syntax
* JSON export
* XML export (preview)
* Anonymization (preview)
* Partial support for compressed image codecs on .NET Core, Xamarin, Mono and Unity platforms
* C-GET SCU support
* Substantially reworked network functionality
* Support for SOP Class Extended Negotiation
* Support for registering private UIDs
* and lots more!

See [change log](https://github.com/fo-dicom/fo-dicom/blob/3.0/ChangeLog.md) for all details.

There are a few **breaking changes** in the API since version 2.0.x, most notably

* `ChangeTransferSyntax` methods have been renamed to `Clone`
* `DicomDataset.Get<T>(DicomTag, int n = 0)` now throws if `T` is the specified tag is existing but empty. The exception is when `T` is an array (e.g. `T = string[]`), then an empty array is returned. Another workaround is to explicitly use either of the default value overload of `Get`, i.e. `DicomDataset.Get<T>(DicomTag, T defaultValue)` or `DicomDataset.Get<T>(DicomTag, int n, T defaultValue)` where `n` is the multivalue index.
* `DicomDataset.Add` now performs pure add; if the specified tag already exists in the dataset, the method will throw. To add a potentially already existing tag to the dataset, use `DicomDataset.AddOrUpdate`.
* `DicomServer<T>` constructor is declared obsolete; use `DicomServer.Create<T>` to instantiate a DICOM server object

For a full list of available NuGet packages, consult the [README](https://github.com/fo-dicom/fo-dicom/blob/3.0/README.md) page or visit [NuGet](https://www.nuget.org/packages?q=fo-dicom)!

Go and grab your *fo-dicom* 3.0.0 packages already today, and Happy *fo-dicom*:ing!

/ The contributors via Anders @ Cureos