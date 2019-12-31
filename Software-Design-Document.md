## Software Design Document
<h3><a href="#intro">1. Introduction</a></h3>
<ul>
<li><a href="#purpose">Purpose</a></li>
<li><a href="#goal">Design Goals</a></li>
<li><a href="#def">Definitions</a></li>
<li><a href="#ref">References</a></li>
<li><a href="#over">Overview</a></li>
</ul>

<h3><a href="#designn">2. Architecture Design</a></h3>
<ul>
<li><a href="#SDA">Simulation Design Approach</a></li>
<li><a href="#UCD">Use Case Diagram</a></li>
<li><a href="#AD">Activity Diagram</a></li>
<li><a href="#INT">Interface Design</a></li>
</ul>

<h3><a href="#arch">3. System Architecture</a></h3>
<ul>
<li><a href="#dm">Data Management</a></li>
<li><a href="#map">Hardware/software mapping</a></li>
<li><a href="#ac">Access control and security</a></li>
</ul>

<h2 id="intro">1. Introduction</h2>
<h3 id="purpose">Purpose</h3>
<p>The purpose of this SDD is to describe the implementation of the Fatigue Detection System. The Fatigue Detection System is designed for drivers' to detect their fatigue level.</p>
<h3 id="goal">Design Goals</h3><p>In recent years, road accidents have increased significantly. Accidents involving sleepy drivers tend to be particularly serious since the sleepy driver does not have a quick enough reaction time. Therefore, there is a need for a system to measure the fatigue level of the driver. Afterward, according to these measurements, the system alerts the driver when he/she feels drowsy to avoid accidents. The aim of our project is to detect the users' face and observe the change in facial characteristics to prevent any accidents caused by fatigue driving. One of the most important features is that the system warns drivers that they need to take an early break.</p>
<h3 id="def">Definitions</h3>
<table>
<thead>
<tr>
<th>Term</th>
<th>Definition</th>
</tr>
</thead>
<tbody>
<tr>
<td>User</td>
<td>The driver.</td>
</tr>
<tr>
<td>SDD</td>
<td>Software Design Document</td>
</tr>
<tr>
<td>UI</td>
<td>User Interface.</td>
</tr>
<tr>
</tbody>
</table>
<h3 id="ref">References</h3>
<a href="http://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/12/SDD-ieee-1016-2009.pdf">http://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/12/SDD-ieee-1016-2009.pdf</a>
<p>[1] H. Lei, F. Ganjeizadeh, P. Jayachandran and P. Ozcan, "A statistical analysis of the
effects of Scrum and Kanban on software development projects", 2016.</p>
<h3 id="over">Overview</h3>
<p>This document contains ‘Architecture Design’ and ‘System Architecture’ topics. ‘Architecture Design’ contains ‘Simulation Design Approach’, ‘Use Case Diagram’, ‘Activity Diagram’ and ‘Interface Design’ subheadings and ‘System Architecture’ contains ‘Data Management’, ‘Hardware/Software Mapping’ and ‘Access Control and Security’ subheadings.</p>

<h2 id="designn">2. Architecture Design</h2>
<h3 id="SDA">Simulation Design Approach</h3>
<p>While developing this system, we used Scrum. Scrum is incremental and iterative. In scrum, the main work is divided into sprints which should be completed within a certain period of time which could be 30 days on average. Iteration length of every sprint must be equal because scrum is an agile development methodology. Every Sprint includes tasks that have own story points and risk points. The development team should have a daily meeting every morning which should be a maximum of 15 minutes. Scrum has three main roles which are product owner, scrum master, and development team. The product owner is the person who delivers the requirements, the scrum master is the person who manages the development team. The development team is the group of developers who work on the project according to schedule. There are some advantages of Scrum. The first advantage is that it is easier to cope with changes because of short sprints and constant feedback. Another advantage is problems can be handled swiftly due to morning meetings. Also, it makes it possible to create quality products at scheduled times. [1] Our work plan was designed according to this guide</p>
<img src="https://user-images.githubusercontent.com/38735984/71625646-fd9d0a80-2bf9-11ea-9275-cab2befe18ef.png" alt="">
<h3 id="UCD">Use Case Diagram</h3>
<img src="https://user-images.githubusercontent.com/48918029/70712653-4f3a2f80-1cf5-11ea-9b8c-7ebd38c6133c.png" alt="">
 <br>
<b>Description: </b> <br>
	Figure 2 shows the use case diagram when the driver starts the system. When the user starts the engine, two cameras start to record. While one of them records the users' face, the other one records the road lanes. Each input gets analyzed and the system will check for fatigue symptoms.
If the recorded symptoms are exceeding the specified limit system will warn the user. <br>
<b>Initial Step-By-Step Description:</b> <br>
1. The system starts to get input from cameras.
<ul>1.1. The dashcam starts recording the driver.</ul>
<ul>1.2. Front cam starts recording the road lanes.</ul>

2.Analysis of the inputs from the cameras
<ul>2.1. If there are any fatigue symptoms on the users’ facial expressions it will record it as a symptom.</ul>
<ul>2.2. If the user does not follow the road lanes it will be recorded as a symptom.</ul>
3. If recorded symptoms exceed a certain level warn the user.

<h3 id="AD">Activity Diagram</h3>
<img src="https://user-images.githubusercontent.com/48918029/70712657-52cdb680-1cf5-11ea-8b9d-2eb3ad430989.png" alt=""><br>
This diagram shows the flow of the system. When the system starts working, it will get inputs from two different cameras simultaneously (dashcam and front cam) and analyze it for fatigue symptoms. This process repeats as long as the system is on or until fatigue is detected.
<h3 id="INT">Interface Design</h3>
<p align="center">
<b>Figure 1 - UI design (Dash camera is selected)</b>
<br/>
<img src="https://user-images.githubusercontent.com/48918029/71623919-a8a8c680-2bf0-11ea-95b2-4f6603fb7a98.png" alt="">
<br/>
<p align="center">
<b>Figure 2 - UI design (Front camera is selected)</b>
<br/>
<img src="https://user-images.githubusercontent.com/48918029/71623921-aa728a00-2bf0-11ea-8591-c63cb5cff304.png" alt="">
<br/>
<p>The user interface will consist of 3 parts. The first one is for cameras. The user will be able to switch between these cameras. The second part will be the output box. This box will print the output of each frame that was received from both cameras. The third part will consist of a dropdown box that contains a different algorithm that can be selected, and a parameter section that will allow the user to change the parameters of the algorithms. After making changes in these parts, the user will be able to click on the ‘Apply’ button and get outputs from different algorithms and parameters. If the fatigue level starts increasing, the output box will give alert both as in text and in sound.</p>
<h2 id="arch">3. System Architecture</h2>
<h3 id="dm">Data Management</h3>
<p>This fatigue detection system will work on a computer. Due to this, the data that we obtained from users' driving session will be stored in the computer.</p>
<h3 id="map">Hardware/software mapping</h3>
<img src="https://i.hizliresim.com/p5lBbL.png"> <br>
<ul>
<li>Camera 1: This camera will be used for monitoring drivers' behaviour.</li>
<li>Camera 2: This camera will be used for lane tracking.</li>
</ul>
<b>Preprocessing</b>
<p>
Preprocessing can be refered as preperation process of giving the data that was obtained from camera 1 and camera 2 as our input for next step(ML Techniques). We will be using OpenCV library for this process.
</p>
<b>Machine Learning Techniques</b>
<p>
The process of learning begins with observations of data, such as examples, direct experience, or instruction, in order to look for patterns in data and make better decisions in the future based on the examples that we provide. There are three type of machine learning techniques: <br>
1. Unsupervised Learning<br>
2. Supervised Learning<br>
3. Reinforcement Learning<br>
We will use Scikit Learn, Tensorflow/Keras libraries for the Fatigue Detection system.
</p>
<h3 id="ac">Access control and security</h3>
<p>In this system, when the driver starts to drive and the system starts to receive input. We store the data and only the computer uses the data we obtain while the driver is driving. Therefore, no security problems will be encountered.</p>
