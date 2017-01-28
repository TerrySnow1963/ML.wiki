#The ML Repository

I aim to keep a group of python files and data that I am using and developing to learn machine learning and python.

The test application that I am doing is image classification in supervised learning, where I am using a set of scanned gray scale images of simple hand drawn faces, and classify them into smiley or not smiley.

# The Faces
The faces were drawn in a thickish black niko pen on an A4 sheet of paper that had been divided into 24 sections (6 by 4).

On each page were 12 smiley faces and 12 not smiley faces.

I drew one page, then I had each of my 4 kids draw a page.

The pages were then scanned in (as greyscale), I did the scanning individually for each image with a fixed image size.

On reflection, I should have done this as a single scan and wrote some python to split the images up.

# The naming convention

All files were stored in one directory, with a name of the form ScanNNNX.jpeg, where NNN is a zero based file counter, and X is 'S' for smiley, or 'N' for not smiley

# The preprocessing

I initially implemented a classifier on the raw data, then I have tried normalising the images to remove some of the biasing that existing in the images. The normalising includes cropping to centre, then scale to 100 by 100.

I have cleaned up the edge detection, no longer looking for threshold blackish single pixel, not looks at a threshold mean for row and column in the image, this has improved rejection of scanner noise.