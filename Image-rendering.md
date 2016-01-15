**NOTE! This image rendering API applies to version 2.0.0 and later of _fo-dicom_.**

We have implemented an image abstraction layer that facilitates the adoption of *fo-dicom* image rendering functionality to various platforms.

We have introduced an interface `IImage` to represent an image object. This interface has been implemented for `System.Drawing.Image` (`WinFormsImage`) and `System.Windows.Media.Imaging.WriteableBitmap` (`WPFImage`), but is intended to be implemented for the relevant image types on any platform that we target in the future (`WriteableBitmap` on the *Universal Windows Platform*, `CGImage` on *iOS*, `Bitmap` on *Android* etc.).

The `IImage` interface is minimal; its only operational method is `DrawGraphics`, which is used to draw image layers when rendering a `CompositeGraphic`. 

For consumers of `IImage` on different platforms, the most important interface method is however

    T As<T>();

which allows you to cast the `IImage` object to the real image type on whatever platform you are targeting!

Which `IImage` implementation to use is determined in the new `ImageManager` class (compare with `LogManager` and the recently added `IOManager`). To select *Windows Forms* based imaging:

    ImageManager.SetImplementation(WinFormsImageManager.Instance);

To select *WPF* based imaging:

    ImageManager.SetImplementation(WPFImageManager.Instance);

In the current implementation, the *Windows Forms* implementation is selected by default.

To encompass the introduction of `IImage`, the public API has been changed as follows:

```IGraphic {```<br />
```IImage RenderImage(ILUT lut);```<br />
~~```System.Drawing.Image RenderImage(ILUT lut);```~~<br />
~~```System.Windows.Media.Imaging.BitmapSource RenderImageSource(ILUT lut);```~~<br />
``` } ```<br />

```DicomImage {```<br />
```IImage RenderImage(int frame = 0);```<br />
~~```System.Drawing.Image RenderImage(int frame = 0);```~~<br />
~~```System.Windows.Media.ImageSource RenderImageSource(int frame = 0);```~~<br />
``` } ```<br />

The direct (and only practical) consequence of these changes to the public API is that to get the real image object, it will be necessary to use the `As<T>()` "cast operator".

For example, in a *Windows Forms* application (provided `ImageManager` is using the `WinFormsImageManager` implementation):

    Bitmap renderedImage = dicomImage.RenderImage().As<Bitmap>();

And in a *WPF* application (provided `ImageManager` is using the `WPFImageManager` implementation):

    WriteableBitmap renderedImage = dicomImage.RenderImage().As<WriteableBitmap>();

With these changes, it is now completely possible to maintain for example the `DicomImage` implementation in a platform-agnostic core library, whereas the `WinFormsImage` and `WPFImage` implementations can be moved to a *Windows desktop* specific support library. What's more, on the *Mono* platform where WPF is not available, the `WinFormsImage` implementation can still be included in a *Mono* specific support library (see #13).

### Platform specifics

#### iOS
On *iOS*, an `IImage` object can be cast, using the `As<>()` method, to `CGImage`, `UIImage` and `CIImage`.

#### Android
On *Android*, an `IImage` object can be cast, using the `As<>()` method, to `Android.Graphics.Bitmap`.

#### Universal Windows Platform
On the *Universal Windows Platform*, an `IImage` object can be cast, using the `As<>()` method, to `WriteableBitmap` or any of its superclasses, i.e. `BitmapSource` or `ImageSource`.

#### Mono
On *Mono*, the `WinFormsImageManager` is re-used, meaning that the `IImage` object can be cast to `Bitmap` or its superclass `Image`.