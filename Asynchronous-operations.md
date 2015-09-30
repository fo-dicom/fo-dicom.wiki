**_NOTE!_ The API described here is work-in-progress and is currently only available from the _development_ branch. It is _not_ included in any NuGet release.**

There is ongoing work (issue [#65](https://github.com/fo-dicom/fo-dicom/issues/65)) to implement the `async`/`await` pattern (or [Task-based Asynchronous Pattern, TAP](https://msdn.microsoft.com/en-us/library/hh873175.aspx)) in *fo-dicom*.

Right now, the public API is extended with the following methods for reading and writing DICOM files and directories:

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

To read a DICOM file asynchronously with this updated API, you can now make the call:

    var dicomFile = await DicomFile.OpenAsync("some file name");

To save an existing file:

    await dicomFile.SaveAsync("some other file name");

The legacy approach using `Begin` and `End` constructs ([Asynchronous Programming Model, APM](https://msdn.microsoft.com/en-us/library/ms228963.aspx)) is still maintained in the public API, but where applicable these methods have been transformed into *extension methods*. The *APM* methods have been declared `[Obsolete]` and may eventually be removed entirely from the *fo-dicom* project.