For grayscale images, *fo-dicom* by default applies the rendering options available in the DICOM dataset when rendering the actual image with `DicomImage.RenderImage`.

If you would like to bypass the `DicomImage` method and apply a user-defined LUT, you may define an `ImageGraphic` object and call the `ImageGraphic.RenderImage(ILUT)` method. However, it is then important to note that dataset information such as bits stored, rescale intercept and slope, window center and width, LUT shape etc. are not automatically taken into account. These components have to be manually incorporated into a composite LUT.

The `GrayscaleRenderOptions` class contains a flag `Monochrome1` which indicates whether the image should be rendered via the `Monochrome1` or `Monochrome2` color table. To override this color table upon rendering the image, for example using a color table loaded from file via `ColorTable.LoadLUT` or by composing a 256 item `Color32` array, the following helper method can be applied to create an LUT that simultaneously accounts for the image properties specified in the dataset:

    public static ILUT CreateFromDataset(DicomDataset dataset, Color32[] colorTable)
    {
      var options = GrayscaleRenderOptions.FromDataset(dataset);

      var composite = new CompositeLUT();
      OutputLUT output;

      if (options.RescaleIntercept != 0.0 || options.RescaleSlope != 1.0)
      {
        composite.Add(new ModalityLUT(options));
      }

      composite.Add(VOILUT.Create(options));
      composite.Add(
        output =
        new OutputLUT(colorTable ?? (options.Monochrome1 ? ColorTable.Monochrome1 : ColorTable.Monochrome2)));

      if (options.Invert)
      {
        composite.Add(new InvertLUT(output.MinimumOutputValue, output.MaximumOutputValue));
      }

      return new PrecalculatedLUT(composite, options.BitDepth.MinimumValue, options.BitDepth.MaximumValue);
    }
