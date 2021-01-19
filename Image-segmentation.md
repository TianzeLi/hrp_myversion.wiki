(**_TODO: Need to provide more details in this page._**)

We develop the image segmentation to detect the boundary of the lawn and dedicate the `am_vision` to contain the source code in `scripts` and sample pictures in the `samples` folder. 

We adopt the OpenCV3 library and code with its python interface, as its libraries in python will be interpreted in C++ so that the difference in speed is negligible (saw somewhere says the speed drop is around ~4%). The major OpenCV version here is 3, but should not to too hard to transfer to OpenCV 4, if the latter version is installed. 

>Python-OpenCV is just a wrapper around the original C/C++ code. It is normally used for combining best features of both the languages, Performance of C/C++ & Simplicity of Python.

In general, we define and obtain features in the RGB (actually in its equivalent HSV space), pixel location adjacency, texture and depth. With the selected features, we do the clustering with Kmeans. 

The main pipeline is coded in the [boundary_detect.py](https://github.com/TianzeLi/hrp_myversion/blob/master/am_vision/scripts/boundary_detect.py) with moderate comments. We appreciate that all the methods/functions we desired are available in the OpenCV3 library. The pipeline here, however only has the standalone version that is not integrated with ROS yet. 

To run the current pipeline, simply run `./am_vision/scripts/boundary_detect.py`

For the samples, p1,2,3,4 in both RGB and depth are recorded during the test in the real scenario. The other two, one from a google image search result and the other from google map street scene.  

A brief introduction to OpenCV is available at [link](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_tutorials.html).

For the learning-based methods, could refer to [a slide](https://www.cs.toronto.edu/~tingwuwang/semantic_segmentation.pdf) as a bried introduction.