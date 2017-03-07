#### *Issue is resolved in version 3.0.1. This workaround applies to version 3.0.0 and earlier*
Due to issues in the Microsoft .NET Native build tools, the *fo-dicom* class library is not fully Windows Runtime compatible, and therefore cannot be built with the .NET Native tool chain enabled in *Universal Windows Platform* applications.

Typically, the *Compile with .NET Native tool chain* checkbox is checked in Release mode for UWP applications, and it is also a requirement for uploading a UWP application to *Windows Store* that the application is built with the .NET Native tool chain.

In 3.0.1 and later versions of *fo-dicom*, this issue will be resolved. For 3.0.0 and earlier versions the following workaround exists for successfully building a UWP application containing *fo-dicom* for .NET Native:

In the application's project *Properties* folder, the *Default.rd.xml* file, add the following section within the `<Directives>` block,

    <Library Name="Dicom.Core">
      <Type Name="System.Collections.Generic.IDictionary{Dicom.DicomTag, Dicom.DicomItem}" MarshalStructure="Excluded" />
      <Type Name="System.Collections.Generic.IList{Dicom.DicomDataset}" MarshalStructure="Excluded" />
      <Type Name="System.Collections.Generic.IList{Dicom.IO.Buffer.IByteBuffer}" MarshalStructure="Excluded" />
      <Type Name="System.Collections.Generic.IList{System.UInt32}" MarshalStructure="Excluded" />
    </Library>
