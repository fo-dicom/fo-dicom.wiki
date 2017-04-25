    using static Dicom.DicomTag;
    var ds = DicomFile.Open(fileName).Dataset;

Call | Result
--- | ---
 | 
**CS, Code String** | 
`ds.Get<string>(ImageType, -1)` | "ORIGINAL\PRIMARY\AXIAL"
`ds.Get<string>(ImageType)`| "ORIGINAL"
`ds.Get<string>(ImageType, 2)`| "AXIAL"
`ds.Get<string[]>(ImageType)`| { "ORIGINAL", "PRIMARY", "AXIAL" }
`ds.Get<DicomCodeString>(ImageType)`| `DicomCodeString` [ "ORIGINAL", "PRIMARY", "AXIAL" ]
 | 
**DA, Date** | 
ds.Get<string>(StudyDate) | "19990505"
ds.Get<DateTime>(StudyDate) | `DateTime` May 5, 1999
ds.Get<DicomDate>(StudyDate) | `DicomDate` May 5, 1999
 | 
**DS, Decimal String** | 
`ds.Get<string>(ImageOrientationPatient, -1)` | "1\0\0\0\1\0"
`ds.Get<float>(ImageOrientationPatient)`| 1
`ds.Get<double>(ImageOrientationPatient, 2)`| 0
`ds.Get<decimal[]>(ImageOrientationPatient)`| { 1, 0, 0, 0, 1, 0 }
`ds.Get<DicomDecimalString>(ImageOrientationPatient)`| `DicomDecimalString` [ 1, 0, 0, 0, 1, 0 ]
 | 
**TM, Time** | 
ds.Get<string>(StudyTime) | "105234.530000"
ds.Get<DateTime>(StudyTime) | `DateTime` 10:52:34.53 (default date)
ds.Get<DicomTime>(StudyTime) | `DicomTime` 10:52:34.53
