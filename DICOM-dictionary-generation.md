## Introduction
*fo-dicom* contains pre-defined DICOM tags and UIDs in the `DicomTag` and `DicomUID` classes, respectively, and the library also holds a property dictionary associated with these tags and UIDs.

Recently, the DICOM community started publishing the new standard documents in *Docbook XML* format. *fo-dicom* now utilize these documents to efficiently generate tags and UIDs based on the latest publication of the standard. The steps associated with this code and document generation are described below.

## Files of interest
The following T4 template files in the *DICOM* class library project are involved in the code and document generation:

| File | Generates | Comment |
| ---- | --------- | -------|
| T4/dictionarymethods.t4 |   | Contains common C# methods for parsing and code generation |
| Dictionaries/DICOM Dictionary.tt | Dictionaries/DICOM Dictionary.xml | XML file listing detailed properties of the tags and UIDs |
| DicomAnonymizerGenerated.tt | DicomAnonymizerGenerated.cs | Anonymizer profiles in the DICOM standard |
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
To generate new files for an updated version of the standard, follow these steps:

1. Open a command prompt and `cd` to the *DICOM/Dictionaries* sub-folder.
2. Locate the *TextTransform.exe* utility (e.g. in *C:\Program Files (x86)\Common Files\Microsoft Shared\TextTemplating\14.0*) and run the following command:  
`"C:\Program Files (x86)\Common Files\Microsoft Shared\TextTemplating\14.0\TextTransform" "DICOM Dictionary.tt"`  
Depending on the capacity of your internet connection, this action will take a while since the latest *Docbook* documents will be fetched from the web during T4 document generation.
3. When code generation is complete for the *DICOM Dictionary.tt* file, `cd` to the `DICOM` sub-folder and perform the same procedure for files *DicomAnonymizerGenerated.tt*, *DicomTagGenerated.tt* and *DicomUIDGenerated.tt*.
4. Finally, the *Dictionaries/DICOM Dictionary.xml* needs to be manually compressed to an archive in the *gzip* format. One archiver capable of handling the *gzip* format is [7-zip](http://7-zip.org/). Compress the dictionary file to an archive with the name *DICOMDictionary.xml.gz* (no white spaces in the file name) to replace the old copy of the *gzip*ped file in the *Dictionaries* directory.

## Debugging
NOTE! Recently the DICOM core code files were placed in the shared files project *DICOM.Shared*. T4 generation cannot be performed on files in a shared project. To perform T4 debugging, first create a temporary (C# class library) project containing at least the *.tt* and *.t4* files.

During debugging, it is convenient to read from local copies of the DICOM *Docbook* XML documents. There is support for such a workflow in the *T4/dictionarymethods.t4* file, which automatically applies to the three *.tt* T4 template files.

First, download the latest copies of the three *Docbook* XML documents of interest, and place the copies in the *T4* folder. Next, change the first line in the *T4/dictionarymethods.t4* file to the following:

    <#@ template debug="true" hostspecific="true" language="C#" #>

i.e. both the `debug` and the `hostspecific` attributes should be set to `true`. 

After completing these steps, you may now perform T4 code/document generation as described in the previous section, and the T4 generation will then access the local *Docbook* copies instead of retrieving them from the web. You may also debug the T4 templates by selecting "Debug T4 Template" instead of "Run Custom Tool" in the context menu.