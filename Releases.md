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