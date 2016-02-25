The following steps need to be taken to sufficiently implement a new DICOM Value Representation (VR):

1. In class `DicomVR`, add new `static` `readonly` field named like the VR code.
2. In *DicomElement.cs*, add new class representing the added VR. The new class should be named `Dicom`*`ValueRepresentationName`*.
3. Add the new `DicomVR` field to list of known value representations to the field `DicomDictionary.UnknownTag`.
4. In the `OnElement` implementation of `DicomDatasetReaderObserver` (namespace `Dicom.IO.Reader`), add handling of the new value representation in the `switch` statement.
5. In the `DicomDataset.Add<T>(DicomTag tag, params T[] values)` method, add handling of tags using the new value representation.