# Installation Procedure
This section describes a how-to tutorial in retrieving the project and how to get the project runnable on a new local machine.
## Configuring Application
To receive access to the project, please con-
tact support@sci.utah.edu. Once given ac- cess, use Git to clone the repository from gforge.sci.utah.edu/git/mlm/USC/ParaCELLsys. The project is mainly done in Python and has code that connects to the GPU. To have OpenGL bridged properly with Python, install SIP and PyQt on the system. Make sure
they are connected to Python properly. [Dun], Additionally, install all the other dependencies required to run plot- ParallelData_pos_newFormat.py with no errors in the output log. All required data to run the python script are included inside of paraCELLsys/data/ directory.
If your computer has supported CUDA cores pro- grammable via C, please install CUDA on the machine and sync with Python’s library PyCUDA. Doing so will allow you to run the script computeCellGaussian.py.
## Using Application
Within the User Interface offers several interesting tools.
### Main Window (ParaCELLsys)
As seen in Figure 1, There are two modes with the same functionality to interact with the data. The figure to the left is the regular-view and the figure to the right is the height- map in Section 5.2.4.5.
### Menu Bar
Focusing on the main window named ParaCELLsys, tools in the menu bar allows the ability to toggle between the height-map view spoken in Section 5.2.4.5 and the regular- view. Toggling between the two views can also be done with the shortcut(CTRL-Y).
### Main Window
The main window is the core functionality tool in Para- CELLsys. We will be mainly talking about the functionality of some useful tools inside of the main window.
#### Cell Transparency
After getting OpenGL to render the data, transparency to the data became a strong advantage. Transparency quickly dis- tinguishes areas with stronger density clusters in specific re- gions. Between the scale range of [0,1], we choose the value 0.2 as the alpha value to help recognize regions of clustering quickly as seen in Figure 13.
#### Box Filter
The next thing supported is the idea of rescaling the entire dataset view using a drag technique for selection as seen in Figure 14.
By doing a box filter, the user is able to view the specific dataset region the user is interested in. To initiate the box filter, the user holds down the left-mouse button and drags it over the region interested in viewing and releases the but- ton. The view is then adjusted accordingly when the user releases the left-click to reproduce a new normalized KD- Tree for nearest-neighbor lookup. To reset the filter back to the original drawing, the user right-clicks on the dataset.
When an illegal operation is performed during the box fil- ter the user defines, an error message alerts the user explain- ing the nature of the error as seen in Figure 15.
#### Zoom-in/Zoom-out Filtering
One of the flaws of the box filter is that there is no zoom-out method using the box filter without reseting to the original view. To account for this, another zoom method is added al- lowing the user to zoom-in/zoom-out of the dataset in real- time. The procedure is done by holding the right-mouse but- ton down and dragging the mouse to the right to zoom-in; likewise dragging the mouse the left would zoom-out of the dataset to see a larger view region. To represent results of this feature, we show a data region larger than the captured original view as seen in Figure 16 using our zoom-out tool.
#### Zoom-in/Zoom-out & Box Filtering Combined
In Figure 17 shows the combination of using the zoom- in/zoom-out tool on the data followed by initiating the box filter using the rectangular tool to zoom-in to a particular re- gion. Using the two tools hand-in-hand allows the ability to most efficiently explore the dataset.
#### Normal/Height Map View
We offer two types of views inside of ParaCELLsys. The Normal view allows the user to interact with the cells as shown in most other example figures shown earlier in this pa- per. There is an additional view offered on the dataset called height-map visualization. Viewing the height-map performs all the same functionality with interaction as the normal- map.
The difference with the height-map tool is that an image is generated using Gaussian blurring described in Section 2.3. We then show the height-map field rather than the vertex buffer object of cell points with the same user-interactions on the re-rendered dataset. Figure 18 and Figure 19 show some of the similar interactions previously shown the normal-map view.
#### Shortcut-Keys
There are several tools that allow the user to quickly perform certain queries. The menu-bar has a list of the different short- cut keys that can be applied. We list the current shortcut-keys that are available in ParaCELLsys.
• CTRL-Y - Swap between normal/height map view
• CTRL-Q - Quit application