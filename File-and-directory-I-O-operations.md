**Currently applies to _development_ branch only!**

For portability reasons the file and directory I/O operations are now interface-based. In the regular code, instead of calling methods e.g. from `System.IO.File`, `System.IO.DirectoryInfo`, `System.IO.Path`, all these operations are accessed via `Dicom.IO.IOManager`.

`IOManager` is an abstract class, and it publicly exposes the following static properties and methods:

    IPath Path { get; }
    IFileReference CreateFileReference(string fileName);
    IDirectoryReference CreateDirectoryReference(string directoryName);

Similar to `LogManager`, `IOManager` holds an `IOManager` derived implementation object for actually performing the requested I/O operations.  For the current .NET based version of *fo-dicom*, there is `DesktopIOManager` that makes use of the `DesktopPath`, `DesktopFileReference` and `DesktopDirectoryReference` implementations, respectively. When *fo-dicom* is eventually transferred to other platforms, it is simple to implement platform specific `IOManager`, `IFileReference` etc. classes to provide corresponding I/O functionality on these platforms.

The public API of *fo-dicom*  has not changed at all from this refactoring. All *fileName* and *directoryName* methods remain intact.

For this I/O interface approach to stay functional, it will require some discipline from the *fo-dicom* contributors:

* For all file- and directory-based I/O, use `IOManager`. 
* If a specific I/O operation is missing from the interfaces, add it to the relevant interface and implement it in the corresponding `Desktop`... class. 
* Except in the `Desktop`... I/O interface implementations, DO NOT use the following classes from the `System.IO` namespace: `File`, `Directory`, `FileInfo`, `DirectoryInfo`, `FileStream`, `Path`.
