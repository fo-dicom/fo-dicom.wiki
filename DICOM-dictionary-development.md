## Introduction
*fo-dicom* contains pre-defined DICOM tags and UIDs in the `DicomTag` and `DicomUID` classes, respectively, and the library also holds a property dictionary associated with these tags and UIDs.

Recently, the DICOM community started publishing the new standard documents in *Docbook XML* format. *fo-dicom* now utilize these documents to efficiently generate tags and UIDs based on the latest publication of the standard. The steps associated with this code and document generation are described below.

## Files of interest
The following T4 template files in the *DICOM* class library project are involved in the code and document generation:

| File | Generates | Comment |
| ---- | --------- | -------|
| T4/dictionarymethods.t4 |   | Contains common C# methods for parsing and code generation |
| Dictionaries/DICOM Dictionary.tt | Dictionaries/DICOM Dictionary.xml | XML file listing detailed properties of the tags and UIDs |
| DicomTagGenerated.tt | DicomTagGenerated.cs | `DicomTag` objects for all tags in the DICOM standard |
| DicomUIDGenerated.tt | DicomUIDGenerated.cs | `DicomUID`  objects for all unique identifiers in the DICOM standard |

The following *Docbook XML* documents of the DICOM standard are used in the code and document generation:

| Document | Title |
| -------- | ----- |
| [Part 6](http://dicom.nema.org/medical/dicom/current/source/docbook/part06/part06.xml) | Data Dictionary |
| [Part 7](http://dicom.nema.org/medical/dicom/current/source/docbook/part07/part07.xml) | Message Exchange |
| [Part 16](http://dicom.nema.org/medical/dicom/current/source/docbook/part16/part16.xml) | Content Mapping Resource |

By default, these documents are accessed directly from the web during the code/document generation. However, it is possible to perform generation from local copies of the XML document as well, see debugging instructions below.

## Generating tags and UIDs for new standard publication
The generated files in the current version of *fo-dicom* are associated with version **2015b** of the DICOM Standard.

To generate new files for an updated version of the standard, follow these steps: