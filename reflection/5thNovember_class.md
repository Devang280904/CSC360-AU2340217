# Class Reflection --- 5 November 2026

## Topics Covered

-   Understanding the differences between vector and raster graphics
    (SVG and PNG).
-   PNG compression techniques, including scanline filtering and DEFLATE
    encoding.
-   The process of rasterization and concepts such as aliasing,
    anti-aliasing, and raster caching.
-   Different types of spatial filters and the role of convolution
    kernels.
-   Using image filters with SVG elements and managing pixels at image
    boundaries.

------------------------------------------------------------------------

## 1. Understanding Vector and Raster Image Formats

Digital images are generally represented using two approaches: vector
graphics and raster graphics. The main difference is how visual
information is stored. Vector images describe objects using mathematical
properties, whereas raster images consist of individual pixels arranged
in rows and columns.

### Vector Graphics (SVG)

SVG (Scalable Vector Graphics) is a format that represents images
through geometric elements such as lines, curves, circles, and paths. It
uses XML-based descriptions to define the appearance and position of
these elements.

Some important properties of SVG include:

-   **Scalability:** SVG images can be resized or zoomed without losing
    their sharpness because their shapes are calculated mathematically.
-   **Element-level modification:** Individual objects can be accessed
    and modified using CSS or JavaScript.
-   **Storage efficiency:** The file size mainly depends on the
    complexity of the shapes and paths rather than the resolution at
    which the image is displayed.

### Raster Graphics (PNG)

PNG (Portable Network Graphics) stores visual information as a
collection of pixels. Every pixel contains color information, generally
represented using RGB or RGBA values.

Its major characteristics are:

-   **Lossless compression:** PNG preserves the original pixel
    information even after compression and decompression.
-   **Transparency:** It supports an alpha channel, which allows
    different levels of transparency in an image.
-   **Resolution dependency:** Enlarging a PNG beyond its original
    dimensions can make the image appear blurred or pixelated.
-   **Storage requirements:** The amount of image data is influenced by
    its dimensions and color depth.

### How PNG Compression Works

PNG reduces storage requirements through two major operations without
removing any original image information.

1.  **Scanline Filtering:** Before compression, PNG processes individual
    rows of pixel data. It predicts pixel values using neighboring
    information, such as the pixel above or to the left. The differences
    between predicted and actual values are generally easier to
    compress.

2.  **DEFLATE Compression:** After filtering, the data is compressed
    using LZ77 and Huffman coding. LZ77 identifies repeated sequences
    and replaces them with references, while Huffman coding assigns
    shorter binary codes to frequently occurring values.

### Comparison of SVG and PNG

  -----------------------------------------------------------------------
  Feature                 SVG                     PNG
  ----------------------- ----------------------- -----------------------
  Data representation     Geometric shapes and    Individual pixels
                          paths                   

  Resizing                Maintains image quality May lose clarity when
                                                  enlarged

  Editing                 Individual elements can Pixel-level
                          be modified             modifications

  File size               Depends on geometric    Depends on dimensions
                          complexity              and color depth

  Transparency            Supported               Supported through alpha
                                                  channel

  Applications            Logos, icons, diagrams  Photographs,
                                                  screenshots, graphics
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 2. Rasterization and Its Working Process

Rasterization is the process of converting mathematical shapes and
vector-based descriptions into pixels that can be displayed on a screen.

Since display devices operate using a fixed grid of pixels, vector
objects must be converted into this format before they can be displayed.

### Stages Involved in Rasterization

The process can be understood through three main stages:

1.  **Coordinate Transformation:** The coordinates of objects are
    converted into screen coordinates according to the viewport, zoom
    level, and positioning.

2.  **Scan Conversion:** The renderer determines which pixels are
    covered or intersected by the given geometric shape.

3.  **Shading and Blending:** Appropriate colors and transparency values
    are calculated for the selected pixels. If transparent objects
    overlap, their colors are combined with the existing background.

### Aliasing and Anti-Aliasing

When a computer converts smooth curves or diagonal lines into a pixel
grid, the boundaries may appear uneven. This visual problem is known as
**aliasing**.

It happens because the renderer may make a simple decision about whether
a pixel belongs to a shape or not. As a result, curved and diagonal
edges can look like small staircases.

**Anti-aliasing** is used to reduce this effect and make boundaries
appear smoother.

Some commonly used approaches are:

-   **Supersampling (SSAA):** The image is initially rendered at a
    higher resolution and then reduced to its required size. Multiple
    samples are combined to produce smoother pixels.
-   **Multisample Anti-Aliasing (MSAA):** Multiple sample points are
    used to determine the coverage of geometric edges, improving their
    appearance.
-   **Fractional Coverage:** Instead of treating a pixel as completely
    inside or outside a shape, the renderer calculates how much of the
    pixel is covered and adjusts its contribution accordingly.

### Raster Caching

Rendering complex vector graphics repeatedly can require considerable
processing time. To avoid this, graphics systems sometimes store an
already-rasterized version of the content in memory.

This technique is called **raster caching**.

When the same graphic needs to be displayed again, the system can reuse
the stored bitmap or GPU texture instead of repeating the entire
rasterization process.

It provides faster rendering but requires additional memory. Therefore,
it represents a trade-off between memory consumption and processing
performance.

------------------------------------------------------------------------

## 3. Spatial Filtering in Raster Images

Spatial filtering is a technique used to modify an image by processing
the intensity values of its pixels and their neighboring pixels.

It generally uses a small matrix called a **kernel** or filter mask.
This matrix moves across the image and performs calculations on local
pixel neighborhoods, such as a 3 × 3 region.

### Major Categories of Spatial Filters

**1. Smoothing Filters (Low-Pass Filters)**

These filters reduce unwanted noise and sudden intensity variations in
an image.

Examples: - Box Filter: Calculates the average of neighboring pixel
values. - Gaussian Filter: Applies greater importance to pixels near the
center of the kernel, resulting in smoother and more natural blurring.

**2. Order-Statistic Filters (Non-Linear Filters)**

These filters operate by arranging neighboring pixel values and
selecting a particular value instead of performing weighted
multiplication.

-   Median Filter: Replaces the center pixel with the median of the
    surrounding values. It is particularly useful for removing
    salt-and-pepper noise while preserving important edges.

**3. Edge Detection Filters (High-Pass Filters)**

These filters identify regions where image intensity changes
significantly.

Examples: - Sobel Filter: Uses horizontal and vertical gradients to
identify edges in different directions. - Laplacian Filter: Uses
second-order derivatives to detect sharp intensity changes without
depending on a particular edge direction.

### Understanding Convolution Kernels

A convolution kernel determines how neighboring pixels contribute to the
output pixel.

For example, a box filter gives equal importance to all pixels in its
neighborhood, whereas a Gaussian filter gives more weight to nearby
pixels.

Similarly, Sobel kernels calculate directional intensity changes, while
Laplacian kernels highlight regions with rapid intensity variations.

The selection of a suitable kernel depends on the intended
image-processing operation, whether it is noise reduction, smoothing, or
edge detection.

------------------------------------------------------------------------

## 4. Applying Filters to SVG and Handling Image Boundaries

Although SVG images are based on mathematical shapes, they can also
support image-processing effects through filter elements.

SVG provides elements such as `<filter>` and `<feGaussianBlur>` to apply
effects like blurring and shadows.

When a filter requires pixel-based calculations, the browser or graphics
renderer first converts the relevant vector content into a temporary
raster representation. It then applies the selected filter and combines
the result with the remaining scene.

The general process is:

**SVG Element → Rasterization → Spatial Filtering → Final Composition**

This allows vector graphics to maintain their flexible geometric
representation while also supporting effects that require pixel-level
processing.

### Boundary Handling in Spatial Filtering

When a kernel is applied near the outer edges of an image, some of its
neighboring positions may fall outside the available pixel grid.

To handle this situation, image-processing systems use boundary-handling
techniques. These techniques provide values for missing neighboring
pixels so that filtering can be performed without accessing invalid
memory locations.

The three commonly used methods are:

**1. Zero Padding**

Missing pixels are assumed to have an intensity value of zero. It is
simple to implement, but it can introduce dark regions around image
boundaries.

**2. Edge Clamping**

The nearest available border pixel is repeated to fill the missing
positions. This helps maintain the original border intensity and
prevents unwanted dark edges.

**3. Mirror Reflection**

Pixel values are reflected across the image boundary. This creates a
mirrored extension of the image and generally maintains smoother
transitions near the edges.

Each method has its own advantages, and the appropriate technique
depends on the type of image and filtering operation.

------------------------------------------------------------------------

## Conclusion and Key Learnings

Through these topics, I developed a better understanding of how digital
graphics are represented, rendered, and processed.

The main concepts I learned include:

-   SVG and PNG use different approaches for storing image information,
    with SVG focusing on mathematical geometry and PNG working with
    pixel data.
-   PNG uses scanline filtering and DEFLATE compression to reduce file
    size while maintaining image quality.
-   Rasterization converts vector-based descriptions into pixels through
    coordinate mapping, coverage calculation, and color blending.
-   Anti-aliasing improves the appearance of curved and diagonal
    boundaries by reducing pixelation.
-   Raster caching improves rendering efficiency by storing previously
    processed graphics.
-   Spatial filters use convolution kernels to perform operations such
    as smoothing, noise removal, and edge detection.
-   SVG can support raster-based effects by temporarily converting
    vector elements into pixels.
-   Boundary-handling techniques ensure that spatial filters work
    correctly even when processing pixels near image edges.

Overall, these concepts helped me understand the connection between
vector graphics, raster images, and the image-processing techniques used
in modern graphics systems.
