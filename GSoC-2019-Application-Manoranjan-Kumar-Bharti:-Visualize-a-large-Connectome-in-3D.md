# Final Report
**Student**: Manoranjan Kumar Bharti

**Mentors**: Paula Popa, Lia Domide [[Codemart](https://www.codemart.ro/codemart/zwei/) Romania]

**Project**: Visualize a large Connectome in 3D

**Organization**: INCF
<br>
**Description**: The project is about refactoring the current implementation of connectivity viewer and proposed the solution for the connectivity visualizer in the browser client of TVB and also implement. We need to easily display and interact with up to 1000 regions in a connectivity (1000^2 adjacency matrix) in 2D and 3D. Rendering performance, as well as per-element interaction, is important. Interaction from the user: rotate, zoom, move, edit edges, etc. are all necessary.<br>
# What work was done
### tvb-framework:

https://github.com/the-virtual-brain/tvb-framework/pull/45<br><br>
* proposed the solution for whole new connectivity viewer.<br><br>
* implemented a different connectivity matrix for weight.<br><br>
* implemented a different connectivity matrix for the tract.<br><br>
* partition the whole connectivity in 3 parts.<br><br>
* Moved all the editing option to the right side.<br><br>
* refactor the edge editing operation<br><br>
* Fixed the bug in time series viewer arises due to the low bit container.<br><br>
* implemented drag and drop feature.<br>

# Unmerged Pull Requests
https://github.com/the-virtual-brain/tvb-framework/pull/45

# User Guide
[Guide for the Older version of the connectivity](http://docs.thevirtualbrain.org/manuals/UserGuide/UserGuide-UI_Connectivity.html)

# What's left to do
* Splitting the matrix into parts so that we can use it for 1000*1000 regions.<br><br>
* Implementing the drag and drop for the whole connectivity drawing in the left and right side.<br><br>
* Adding zoom/panning features.<br><br>
* adding the half regions selector.<br><br>
# Acknowledgement
I gratefully acknowledge the assistance of my mentors Lia and Paula for what they did in the project while facing a time and space difference. I have gained a lot as it is my first time working with professional developers, open-source community and an established software program. The experiences and challenges I have been given in the project are profound for my growth and future development. I will keep contributing to the TVB and the fantastic community behind this great project.<br>
And I also thank for understanding the situation when due to Kashmir issue there was internet cut and I was unable to communicate and they show their concern.









