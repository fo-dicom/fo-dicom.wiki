    // Given these prerequisites, DicomDataset.Get<T> yields results as follows:
    using static Dicom.DicomTag;
    var ds = DicomFile.Open(fileName).Dataset;

**CS, Code String**

Call | Result
--- | ---
`ds.Get<string>(ImageType, -1)` | "ORIGINAL\PRIMARY\AXIAL"
`ds.Get<string>(ImageType)`| "ORIGINAL"
`ds.Get<string>(ImageType, 0)`| "ORIGINAL"
`ds.Get<string>(ImageType, 2)`| "AXIAL"
`ds.Get<string[]>(ImageType)`| { "ORIGINAL", "PRIMARY", "AXIAL" }
`ds.Get<DicomCodeString>(ImageType)`| `DicomCodeString` [ "ORIGINAL", "PRIMARY", "AXIAL" ]

**DA, Date**

Call | Result
--- | ---
`ds.Get<string>(StudyDate)` | "19990509"
`ds.Get<DateTime>(StudyDate)` | `DateTime` May 9, 1999
`ds.Get<DicomDate>(StudyDate)` | `DicomDate` May 9, 1999

**DS, Decimal String**

Call | Result
--- | ---
`ds.Get<string>(ImagePositionPatient, -1)` | "0.5\\-3.5\4.25"
`ds.Get<float>(ImagePositionPatient)`| 0.5
`ds.Get<float>(ImagePositionPatient, 0)`| 0.5
`ds.Get<double>(ImagePositionPatient, 2)`| 4.25
`ds.Get<decimal[]>(ImagePositionPatient)`| { 0.5, -3.5, 4.25 }
`ds.Get<DicomDecimalString>(ImagePositionPatient)`| `DicomDecimalString` [ 0.5, -3.5, 4.25 ]

**SS, SignedShort**

Call | Result
--- | ---
`ds.Get<short[]>(OverlayOrigin)` | { 1, -2 }
`ds.Get<short>(OverlayOrigin)` | 1
`ds.Get<short>(OverlayOrigin, 0)` | 1
`ds.Get<long>(OverlayOrigin, 1)` | -2
`ds.Get<string>(OverlayOrigin, 1)` | "-2"
`ds.Get<string[]>(OverlayOrigin)` | { "1", "-2" }
`ds.Get<DicomSignedShort>(OverlayOrigin)` | `DicomSignedShort` [ 1, -2 ]

**TM, Time**

Call | Result
--- | ---
`ds.Get<string>(StudyTime)` | "105234.530000"
`ds.Get<DateTime>(StudyTime)` | `DateTime` 10:52:34.53
`ds.Get<DicomTime>(StudyTime)` | `DicomTime` 10:52:34.53
