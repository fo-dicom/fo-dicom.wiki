Getting data from a `DicomDataset` denoted `ds` works as follows:

Call | Result
--- | ---
 | 
**Code String** | 
`ds.Get<string>(DicomTag.ImageType, -1)` | "ORIGINAL\PRIMARY\AXIAL"
`ds.Get<string>(DicomTag.ImageType)`| "ORIGINAL"
`ds.Get<string>(DicomTag.ImageType, 2)`| "AXIAL"
`ds.Get<string[]>(DicomTag.ImageType)`| { "ORIGINAL", "PRIMARY", "AXIAL" }
`ds.Get<DicomCodeString>(DicomTag.ImageType)`| `DicomCodeString` [ "ORIGINAL", "PRIMARY", "AXIAL" ]
 | 
**Decimal String** | 
`ds.Get<string>(DicomTag.ImageOrientationPatient, -1)` | "1\0\0\0\1\0"
`ds.Get<float>(DicomTag.ImageOrientationPatient)`| 1
`ds.Get<double>(DicomTag.ImageOrientationPatient, 2)`| 0
`ds.Get<decimal[]>(DicomTag.ImageOrientationPatient)`| { 1, 0, 0, 0, 1, 0 }
`ds.Get<DicomDecimalString>(DicomTag.ImageOrientationPatient)`| `DicomDecimalString` [ 1, 0, 0, 0, 1, 0 ]
