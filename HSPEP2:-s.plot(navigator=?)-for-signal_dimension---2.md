| key            | value                                                 |
|----------------|-------------------------------------------------------|
| Status         | Active                                                |
| Author         | Pierre                                                |
| Created        | 19th December, 2013                                   |
| Updated        |                                                       |
| Discussion     |  #Issue 131                                           |
| Implementation |                                                       |

# Background
The issue first appears defining the new apply_function when dealing with high dimension object such as a 3D image. Should the function be applied on the each individual 2D images of the stack or on the 3D image? The difference is made defining the proper signal dimension: stack of image (z|x,y) and 3D image (|x,y,z). For consistency, we should be able to plot 3D image. The plot function should be adapted with an appropriate navigator=. Going further, the user should be able to set the navigator option once for a given object.

# Proposed features

1. Adapt plot() for signal_dimension higher than 2
2. Navigator option stored in "mapped_parameters.plot_options".
3. Define mapped_parameters.plot_options='default'. 

Default navigator option. Mainly depend on signal and navigation dimension. Influence by axes name?

Image

1. a stack of images (z|x,y): signal='image', navigator='spectrum'
2. a 3D images (|x,y,z) : signal='image', navigator=None (sliders)

Spectrum

1. a spectral linescan (x|E) : signal='spectrum', navigator='spectrum'
2. a spectral mapping (x,y|E) : signal='spectrum', navigator='image'
3. a 3D spectral mapping (x,y,z|E) : signal='spectrum', navigator='image' (+sliders)



