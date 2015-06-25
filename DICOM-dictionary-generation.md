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

1. Open the DICOM solution in Visual Studio.
2. In the *Solution Explorer* window, right-click on *Dictionaries/DICOM Dictionary.tt* in the *DICOM* project, and in the context menu, select "Run Custom Tool". Depending on the capacity of your internet connection, this action will take a while since the latest *Docbook* documents will be fetched from the web during T4 document generation. GUI will likely freeze during this process.
3. When code generation is complete for the first *.tt* file, perform the same procedure for files *DicomTagGenerated.tt* and *DicomUIDGenerated.tt*.
4. Finally, the *Dictionaries/DICOM Dictionary.xml* needs to be manually compressed to an archive in the *gzip* format. One archiver capable of handling the *gzip* format is [7-zip](http://7-zip.org/). Compress the dictionary file to an archive with the name *DICOM Dictionary.xml.gz* to replace the old copy of the *gzip*ped file in the *Dictionaries* directory.

## Debugging
During debugging, it is convenient to read from local copies of the DICOM *Docbook* XML documents. There is support for such a workflow in the *T4/dictionarymethods.t4* file, which automatically applies to the three *.tt* T4 template files.

First, download the latest copies of the three *Docbook* XML documents of interest, and place the copies in the *T4* folder. Next, change the first line in the *T4/dictionarymethods.t4* file to the following:

    <#@ template debug="true" hostspecific="true" language="C#" #>

i.e. both the `debug` and the `hostspecific` attributes should be set to `true`. 

After completing these steps, you may now perform T4 code/document generation as described in the previous section, and the T4 generation will then access the local *Docbook* copies instead of retrieving them from the web. You may also debug the T4 templates by selecting "Debug T4 Template" instead of "Run Custom Tool" in the context menu.