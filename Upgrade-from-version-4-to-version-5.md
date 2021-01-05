The version 5 of *Fellow Oak DICOM* includes a complete restructuring of the code base.
It has always been a important requirement for fo-dicom to be usable on as many platforms and for as many systema as possible. While up to version 4 this was done by building several platform specific assemblies and a PCL assemly, the version 5 has only one assembly built against .net standard 2.0. It is intended not to build .netstandard 2.1 or .netcore because fo-dicom has to be able to be used from netframework, which is still a very wide used platform.

Take a look [here](#breaking-changes) at the **breaking changes** that you will have to handle if you upgrade an existing application based on fo-dicom 4 to use version 5.

### Changes

* <u>There is only one library built in NetStandard 2.0 *fo-dicom.core*</u>. So there are no dependency problems any more when having referenced fo-dicom in assembly and also in application. 

* <u>Usage of `Microsoft.Extensions.DependencyInjection`</u>. Instead of setting concrete implementations for interfaces in the various Manager*-classes now version 5 uses DI, which is more state of the art today. There is an extension method to `IServiceCollection.AddDefaultDicomServices()` to add all default implementations for the required interfaces.
If there is no DI container provided, fo-dicom creates its own internally. To configure it, call `new DicomSetupBuilder().RegisterServices(s => ...).Build();`
There are extension methods for this DicomSetupBuilder like `.SkipValidation()` or `SetDicomServiceLogging(logDataPdus, log DimseDataset)`.
The new interface `IServiceProviderHost` manages, if there is an internal ServiceProvider or if to use a given Asp.Net Service Provider.
  * *IFileReferenceFactory:* used to create `IFileReference` instances. Is used internally whenever a Reference to a file is created. By default it creates wrapper around System.IO.File, but you can use it to also create wrapper around other types of streams like for web or ftp etc.
  * *IImageManager:* creates a `IImage` instance. Default is `RawImageManager`, that returns a byte array. call  `IServiceCollection.UseImageManager<MyImageManager>()` to register an other implementation. Fo-dicom also delivers a `ImageSharpManager` via nuget.
  * *ITranscoderManager:* manages the codecs, used by `DicomTranscoder`. Call `IServiceCollection.useTranscoderManager<MyTranscoderManager>()` to register an other implementation.
  * *ILogManager:* creates a concrete implementation of `ILogger`.
  * *INetworkManager:* creates a listner, opens streams or checks connection status.
  * *IDicomClientFactory:* is responsible to return an `IDicomClient` instance. This may be a new instance everytime or a reused instance per host or whateever.
  * *IDicomServerFactory:* creates server instances, manages available ports, etc.
  

* <u>DicomServer uses DI to create the instances of your `DicomService`</>. That means that you can use constructor injection there. So if you registered some instances in DI container, then you can utilize those within your DicomService.

* <u>More asnychronous methods</u>. More methods and interfaces are now asynchronous.

* <u>A new class `DicomClientOptions`</u> holds all the options of a DicomClient to be passed instead of the huge list of parameters.

* <u>`DicomServerRegistration`</u> is a new class, that manages the started servers per IP/Port. So now you can check and query all running DICOM servers and manage them.

* <u>Memory consumption emprovements</u> in IByteBuffer classes. For example by new methods in `IByteBuffer` to directly manipulate/use the data instead of copying it around multiple times.

* <u>Faster and more efficient json serialization/deserialization</u> based on `System.Text.Json` is now included in *fo-dicom.core* without the need to add a extra nuget-package. But you can still include the nuget-package to serialize/deserialize based on `Newtonsoft.Json`.

* <u>Text encoding in DICOM tags</u> is now handled completely different. While you had to add the encoding as parameter when adding a string to a DicomDataset, this is now not necessary any more. When the DicomDataset is serialized into a network- or file-stream, then the encoding is detected from the DicomDataset and this encoding is then used to serialize the strings.

* Switch to IAsyncEnumerator using Microsoft.Bcl.AsyncInterfaces. LanguageVersion is set to 8.0. 
* internal: SCU now sends two presentation context per CStoreRequest: one with the original TS and one with the additional and the mandatory ImplicitLittleEndian. So the chance is higher to send the file without conversion. (#1048)
* Optimize DicomTag.GetHashCode()
* Bug fix: Prevent special characters in association requests from crashing Fellow Oak DICOM (#1104)
* Make DicomService more memory efficient. Use existing streams in PDU and do not create new Memorystreams for every PDU. (#1091)
* Bug fix: No DICOM charset found for GB18030 in .NET Core (#1125)

### Breaking Changes

