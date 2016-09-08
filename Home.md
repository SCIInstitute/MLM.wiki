# Installation Procedure
This section describes a how-to tutorial in retrieving the project and how to get the project runnable on a new local machine.
## Configuring Application
To receive access to the project, please con-
tact support@sci.utah.edu. Once given ac- cess, use Git to clone the repository from gforge.sci.utah.edu/git/mlm/USC/ParaCELLsys. The project is mainly done in Python and has code that connects to the GPU. To have OpenGL bridged properly with Python, install SIP and PyQt on the system. Make sure
they are connected to Python properly. [Dun], Additionally, install all the other dependencies required to run plot- ParallelData_pos_newFormat.py with no errors in the output log. All required data to run the python script are included inside of paraCELLsys/data/ directory.
If your computer has supported CUDA cores pro- grammable via C, please install CUDA on the machine and sync with Python’s library PyCUDA. Doing so will allow you to run the script computeCellGaussian.py.
5.2 Using Application
Within the User Interface offers several interesting tools.
5.2.1 Main Window (ParaCELLsys)
As seen in Figure 1, There are two modes with the same functionality to interact with the data. The figure to the left is the regular-view and the figure to the right is the height- map in Section 5.2.4.5.
5.2.2 Control Center
The Control Center allows the ability to toggle on or off different viewable windows in the hippocampus model. Simply check and uncheck the corresponding boxes to a fil- ter that accommodates the specific assigned tasks seen in Figure 12. By selecting a subset of the checkboxes, the view- ing window adapts accordingly to take full advantage of the explorer window.
