### Prerequisites
When deploying *fo-dicom*, the C/C++ based "native" codec libraries can only be used if the Visual C++ 2013 (*fo-dicom* 1.1.0 through 2.0.2) redistributables are installed. On a VS 2013 development computer this is automatically provided for. On a regular computer, it is however necessary to manually install the redistributables. The Visual C++ 2013 redistributables can be downloaded from [here](https://www.microsoft.com/en-us/download/details.aspx?id=40784).

For releases after 2.0.2, Visual C++ 2015 redistributables are required. If necessary, these can be downloaded from [here](https://www.microsoft.com/en-us/download/details.aspx?id=51682).

### Native codecs on .NET
When installing *fo-dicom* via *NuGet*, a build script *fo-dicom.targets* is inserted into the Visual Studio project. This build script is responsible for fetching the _Dicom.Native*.dll_ associated with the current build architecture to the build output (*/bin*) folder.

The fetch procedure only works if the build architecture of the **project** is set to either *x86* (fetches *Dicom.Native.dll*) or *x64* (fetches *Dicom.Native64.dll*), otherwise you will be prompted in the build log to select an appropriate build architecture.

This means that, when installing via *NuGet*, you will be able to sufficiently build your *fo-dicom* referencing application or class library even in the *Any CPU* architecture setting, but you will not be able to access the native codecs since these libraries will not be copied to the build output folder. To sufficiently access the native codecs via your application, please make sure that the project build architecture is set to *x86* or *x64*.

### Assembly binding redirect
After updating the *fo-dicom* package via *NuGet* in for example your web application, you may encounter a reflection type load exception where the loader error property of that exception indicates that:
> Dicom.dll version 1.0.0.xx couldn't be found.

This is normally a consequence of failing *assembly binding redirect*. The *assembly binding redirect* should ideally be automatically performed during *NuGet* package installation; the *NuGet* package manager will normally run the `Add-BindingRedirect` command for this purpose.

If the assembly binding redirect does fail, you may either run this PowerShell command manually in the *NuGet* package manager console:

    Get-Project –All | Add-BindingRedirect

which should update all _*.config_ files in your VS solution with the correct redirect data, or you may add a section similar to the following to the the *app.config* (for desktop applications) or *web.config* (for web applications) file:

    <dependentAssembly>
        <assemblyIdentity name="Dicom" publicKeyToken="3a13f649e28eb09a" />
        <bindingRedirect oldVersion="0.0.0.0-1.1.0.0" newVersion="1.1.0.0"/>
    </dependentAssembly>

You can find more information on assembly binding redirect here:

* [Package Manager Console Powershell Reference](https://docs.nuget.org/consume/package-manager-console-powershell-reference)
* [NuGet versioning Part 3: unification via binding redirects](http://blog.davidebbo.com/2011/01/nuget-versioning-part-3-unification-via.html)
* [Updating Assembly Redirects with NuGet](http://weblog.west-wind.com/posts/2014/Nov/29/Updating-Assembly-Redirects-with-NuGet)
* [Could not load file or assembly… NuGet Assembly Redirects](http://blog.maartenballiauw.be/post/2014/11/27/Could-not-load-file-or-assembly-NuGet-Assembly-Redirects.aspx)
