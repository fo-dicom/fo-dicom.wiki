**_NOTE!_ The API described here is work-in-progress and is currently only available from the _development_ branch. It is _not_ included in any NuGet release.**

There is ongoing work (issue [#65](https://github.com/fo-dicom/fo-dicom/issues/65)) to implement the `async`/`await` pattern (or [Task-based Asynchronous Pattern, TAP](https://msdn.microsoft.com/en-us/library/hh873175.aspx)) in *fo-dicom*.

### New API
The public API has been extended with the following methods:

    DicomFile
    {
      Task SaveAsync(string fileName)
      static Task<DicomFile> OpenAsync(string fileName)
      static Task<DicomFile> OpenAsync(string fileName, Encoding fallbackEncoding)
      static Task<DicomFile> OpenAsync(Stream stream)
      static Task<DicomFile> OpenAsync(Stream stream, Encoding fallbackEncoding)
    }

    DicomDirectory
    {
      static Task<DicomDirectory> OpenAsync(string fileName)
      static Task<DicomDirectory> OpenAsync(string fileName, Encoding fallbackEncoding)
    }

    DicomClient
    {
      Task SendAsync(string host, int port, bool useTls, string callingAe, string calledAe);
      Task SendAsync(Stream stream, string callingAe, string calledAe);
      Task<bool> WaitForAssociationAsync(int millisecondsTimeout);
      Task ReleaseAsync();
    }

### Usage
To read a DICOM file asynchronously with this updated API, you can now make the call:

    var dicomFile = await DicomFile.OpenAsync("some file name");

To save an existing file:

    await dicomFile.SaveAsync("some other file name");

To asynchronously send a service request to some DICOM server:

    var client = new DicomClient();
    client.AddRequest(new DicomCEchoRequest());
    await client.SendAsync("DICOMSERVER", 11112, false, "SCU", "ANY-SCP");

### Legacy methods
The legacy approach using `Begin` and `End` constructs ([Asynchronous Programming Model, APM](https://msdn.microsoft.com/en-us/library/ms228963.aspx)) is still maintained in the public API, but where applicable these methods have been transformed into *extension methods*. The *APM* methods have been declared `[Obsolete]` and may eventually be removed entirely from the *fo-dicom* project.