To update the DICOM dictionary to the latest official version, in Visual Studio, apply *Run Custom Tool* on the following files in the *DICOM.Core* project:

* Dictionaries/DICOM Dictionary.tt
* DicomTagGenerated.tt
* DicomUIDGenerated.tt

After completed code generation, compress the generated file *Dictionaries/DICOM Dictionary.xml* using a *gzip* compressor, into the compressed file *Dictionaries/DICOM Dictionary.xml.gz*.