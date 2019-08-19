# Visualize a large Connectome in 3D

## **About me**

**Contact Information**

<table>
  <tr>
    <td>Name</td>
    <td>Manoranjan Kumar Bharti ( Nakul Bharti )</td>
  </tr>
  <tr>
    <td>University</td>
    <td>Shri Mata Vaishno Devi University,J&K</td>
  </tr>
  <tr>
    <td>Programme</td>
    <td>B-tech, Computer Science</td>
  </tr>
  <tr>
    <td>E-mail</td>
    <td>knakul853@gmail.com</td>
  </tr>
  <tr>
    <td>Github profile</td>
    <td>knakul853</td>
  </tr>
  <tr>
    <td>Time-Zone</td>
    <td>IST (UTC + 5:30)</td>
  </tr>
</table>
<strong>Personal Background and programming setup:</strong><br>
I am a 3rd-year undergraduate student of Shri Mata Vaishno Devi University, J&K, India.

I am using Ubuntu 16.04 (LTS), and Pycharm community edition and Visual studio IDE for writing all of my code.

Being a student of Computer Science, as part of my curriculum, I have completed some relevant coursework like  Graph Theory, Numerical Analysis, Number Theory, Object-Oriented Programming, Logic in Computer Science, etc. I’m currently enrolled in courses on Machine Learning and Advance Algorithms and complexity and a few others.
Apart from all this, I love Competitive Programming.<br>
Solving mathematical puzzle and modeling real-world problem into a program that is what excites me the most.<br> 

Among all these courses, the basic knowledge of HTML/CSS, Django, python and react helped me to understand this project. For me,3D was fascinating and interesting and that was the sole motivation for selecting this project. Being honest I didn't have any prior knowledge of some of the tech stacks that were mainly required by this project like:<br>
    1.[WebGL](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API)<br>
    2.[OpenGL](https://en.wikipedia.org/wiki/OpenGL_Shading_Language)<br>
    2.[Genshi](https://genshi.edgewall.org/)<br>
and there are many other technologies which play a small role but important like pandas,numpy, etc.<br>
Prior to working with python and all these technologies, my programming knowledge is confined to C/C++, as we all know c/c++ syntactically more complex. Contrastingly, development in python was delightfully intuitive but not with Webgl/OpenGL.<br>

For example, making simple visualizers with matplotlib or seaborn is too easy and you don't need to know much about how all these internally implemented, it has beautiful documentation and community support that make things much easier. For a matter of fact, we have Three.js which is the best cross-browser JavaScript library and API till now for 3D animation in the web browser.<br>

But the sad thing I was not allowed to use this because, after a lot of discussion with mentors, they suggested that it was not benefiting that much. So here I have to go with WebGl.. <br>

Let me introduce you with [The Virtual Brain](https://www.thevirtualbrain.org/tvb/zwei), 
TheVirtualBrain is a framework for the simulation of the dynamics of large-scale brain networks with biologically realistic connectivity. TheVirtualBrain uses tractographic data (DTI/DSI) to generate connectivity matrices and build cortical and subcortical brain networks. The connectivity matrix defines the connection strengths and time delays via signal transmission between all network nodes. Various neural mass models are available in the repertoire of TheVirtualBrain and define the dynamics of a network node. Together, the neural mass models at the network nodes and the connectivity matrix define the Virtual Brain. TheVirtualBrain simulates and generates the time courses of various forms of neural activity including Local Field Potentials (LFP) and firing rate, as well as brain imaging data such as EEG, MEG and BOLD activations as observed in fMRI.

for more information, you can visit it's neat and clean documentation [doc](http://docs.thevirtualbrain.org/)<br>
This tool has lots of components but for me only **visualizer** and **connectivity** was important. Here are the details about the connectivity on which I was excited to work [connectivity documentation](http://docs.thevirtualbrain.org/manuals/UserGuide/UserGuide-UI_Connectivity.html).<br>
I hope you get a bit of idea about the **The virtual Brain**.
I am fairly comfortable with Git and GitHub, having used these over the past months for contributing to Hydra and building my own project and deploying on Heroku.

**Propose solutions for the 2D side of the viewer and POC**<br>
Before I present my solution, let me show you the previous 2D side viewer
![The connectivity viewr](http://docs.thevirtualbrain.org/_images/connectivity_editor.jpg)<br>
pretty colorful isn't it? <br>
well, this implementation has some problems with large data:<br>
       1. With the rendering of large data, the browser freezes and shows unexpected behavior.<br>
       2. With large data the viewer becomes scrollable.<br>
       3. This does not support with the regions of 1000 * 1000<br>
Apart from all these, there is a need to redo the connectivity viewer and display the same information with
**optimization** so we can have support for 1000* 1000 regions.<br>
** Solution:**<br>
With the guidance of both of the mentors  Paula Popa, Lia Domide [[Codemart](https://www.codemart.ro/codemart/zwei/) Romania] I started drawing the different designing of the viewer and finally come up  with this 
![solution](https://req.thevirtualbrain.org/secure/attachment/12731/Connectivity_sample.png)


