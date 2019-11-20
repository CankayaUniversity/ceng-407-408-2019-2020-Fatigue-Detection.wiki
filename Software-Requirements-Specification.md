<h3>
<a href="#intro">1. Introduction</a>
</h3>
<p>
<ul>
<li><a href="#purpose">Purpose</a></li>
<li><a href="#scope">Scope of Project</a></li>
<li><a href="#glossary">Glossary</a></li>
<li><a href="#overview">Overview of Document</a></li>
<li><a href="#ref">References</a></li>
</ul>
</p>
<h3><a href="#overall">2. Overall Description</a></h3>
<p>
<ul>
<li><a href="#perspective">Product Perspective</a></li>
<li><a href="#feature">Product Features</a></li>
<li><a href="#charact">User Characteristics</a></li>
<li><a href="#env">Operating Environment</a></li>
<li><a href="#const">Design and Implementation Constraints</a></li>
</ul>
</p>
<h3><a href="#feat">3. System Features</a></h3>
<p>
<ul>
<li><a href="#funct">Functional Requirements</a></li>
</ul>
</p>
<h3><a href="#req">4. External Interface Requirements</a></h3>
<p>
<ul>
<li><a href="#int">User Interfaces</a></li>
<li><a href="#hardv">Hardware Interfaces</a></li>
<li><a href="#soft">Software Interfaces</a></li>
<li><a href="#commn">Communications Interfaces</a></li>
</ul>
</p>
<h3><a href="#nonf">5. Nonfunctional Requirements</a></h3>
<p>
<ul>
<li><a href="#perf">Performance Requirements</a></li>
<li><a href="#safety">Safety Requirements</a></li>
<li><a href="#sec">Security Requirements</a></li>
<li><a href="#quality">Software Quality Atttributes</a></li>
</ul>
</p>

<h2 id="intro">1. Introduction</h2>
<h3 id="purpose">Purpose</h3>
<p>This document is a software requirement specification for a fatigue detection system that we will
work on. In recent years, road accidents have increased significantly. One of the major reasons for these
accidents, as reported is user fatigue. Accidents involving sleepy drivers tend to be particularly
serious since the sleepy driver doesn't have a quick enough reaction time. Therefore, there is a need
for a system to measure the fatigue level of the driver and alert him when he/she feels drowsy to
avoid accidents. The aim of our project is to detect the user 's face and observe the change in facial
characteristics to prevent any accidents caused by fatigue driving. The features described below are
used to monitor the level of fatigue. One of the most important features is that it warns driversthat
they need to take an early break. [1]
</p>
<h3 id="scope">Scope of Project</h3>
<p>At the beginning of the project, we aimed to minimize traffic accidents. We know that fatigue has a
major impact on the occurrence of accidents. In order to prevent these accidents, we aimed to
create a system that stimulates fatigue to a certain level.
<p>We will thoroughly examine the differences in the users face and eyes constantly and, we will
consider road lanes too. The researches show that the proximity of the user to the lanes on the
road is an important factor. Deviations will have a great effect on fatigue warnings. Because as the
fatigue level of the users' increases, their attention and concentration on the road will decrease.</p>
<p>We will develop our project by adding new ideas parallel to our consultant considering face, eye and
road control. Our document research and previously developed projects will help us to use new ideas
and methods.</p>
</p>
<h3 id="glossary">Glossary</h3>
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
<td>UI</td>
<td>User interface.</td>
</tr>
<tr>
<td>OpenCV</td>
<td>Open Source Computer Vision Library</td>
</tr>
<tr>
<td>BSD</td>
<td>Berkeley Software Distribution</td>
</tr>
</tbody>
</table>

<h3 id="ref">References</h3>
[1]<a href="https://www.researchgate.net/publication/319895202_An_Improved_Fatigue_Detection_System_Based_on_Behavioral_Characteristics_of_Driver" rel="nofollow">An Improved Fatigue Detection System Based on Behavioral Characteristics of Driver</a>
<br>
<br>
<a href="http://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/10/SRS_Simulacrum_2ndEd.pdf">http://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/10/SRS_Simulacrum_2ndEd.pdf</a>

<h3 id="overview">Overview of Document</h3>
<p>This document has five main parts. The first part, “Introduction” explains the main purpose, scope,
glossary, references of this project. The second part, “Overall Description” shows the product
perspective. In the third part, “System features” shows functional requirements. In the fourth part,
“External Interface Requirements” shows user interfaces (which is not needed in our case), hardware
interfaces, software interfaces, and communications interfaces. In the fifth part, “Nonfunctional
Requirements” includes safety requirements, performance requirements, security requirements, and
software quality attributes.</p>

<h2 id="overall">2. Overall Description</h2>
<h3 id="perspective">Product Perspective</h3>
<p>The fatigue detection system will process the images of user and generate a result based on both driver behavioral measures and vehicle-based measures. Driver behavioral measures can be tired and closing eyes, constant yawning, trouble to concentrate etc. Vehicle based measures can be unsafe lane change. Using these measurements, the system will produce a result and according to that result the system will alert the user if s/he needs to take a break or not. </p>
<h3 id="feature">Product Features</h3>
<p>The fatigue detection system will constantly measure behaviors that we have mentioned above. The system will measure any data that can lead to increased fatigue level. According to these results the system alerts the user. </p>
<h3 id="charact">User Characteristics</h3>
<p>The user does not need any skill or knowledge to use the fatigue detection system. The system constantly measures the behaviors that we have mentioned, and it automatically alerts the user if necessary. The system cannot be activated or deactivated manually, it runs as the engine of the car runs.</p>
<h3 id="env">Operating Environment</h3>
<p><b>Data set:</b> To training and testing our system, we will need huge amount of data.</p>
<p><b>Libraries:</b> OpenCV</p>
<p><b>Platform:</b> Visual Studio/C++</p>
<p><b>Related Computer Science Fields:</b> Machine learning, image processing, deep learning<p>

<h3 id="const">Design and Implementation Constraints</h3>
<p>In this fatigue detection system, we need two cameras. First one is for tracking the userbehavior and second one is for lane tracking. </p>

<h2 id="feat">3. System Features</h2>
<h3 id="funct">Functional Requirements</h3>
<p>The system will run when the user starts the car. If the face detection camera can recognize users’ face, the system will process the images and it will compare the results as time goes by. Since there are two cameras, the system will interact with both and the system will combine the data that obtained from both cameras. If multiple symptoms occur, the system will give alert to the user after the analyze of the symptoms. However, only one of the symptoms occurs the system will decide whether that symptom is important or not. According to these results the system will determine fatigue level and it may give alert if the symptom is important.</p>
<h2 id="req">4. External Interface Requirements</h2>
<h3 id="int">User Interfaces</h3>
<p><h5>.Front-end software:</h5> Visual Studio C/C++
   <h5>.Back-end software:</h5>  OpenCV
<h4>What is OpenCV ?</h4>
	OpenCV is an open source computer vision and machine learning software library. OpenCV was built to provide a common infrastructure for computer vision applications and to accelerate the use of machine perception in the commercial products. Being a BSD-licensed product, OpenCV makes it easy for businesses to utilize and modify the code. 
	OpenCV works in harmony with C++. OpenCV contains a lot of beneficial library for our fatigue detection systems for example face recognition, human marking, ribbon tracking.
</p>
<h3 id="hardv">Hardware Interfaces</h3>
<p><h4>Windows</h4>
We will train the fatigue detection system on Windows but it will not work on operating system. Our system will be embedded.
             <h4>Embedded system</h4>
Embedded system is an integrated system that is formed by electronic hardware and software which makes it smart by taking part in any system. The biggest difference of this software’s is that they perform a single task and interact indirectly with the user.
</p>
<h3 id="soft">Software Interfaces</h3>
<p><h4>Windows</h4>
We have chosen Windows operating system for its best support and user-friendliness.
<h4>-Database</h4>
	We need to save users face expressions, ribbon tracking and user’s general behavior for compare our data set and decide to user’s fatigue of user.

<h4>Visual Studio C++</h4>
To develop the fatigue detection system we have decided to use Visual Studio/C++ for its more interactive support.
</p>
<h3 id="commn">Communications Interfaces</h3>
<p>This fatigue detection system should support all semi-autonomous vehicle. The system will make computations and give alert through the vehicles operating system and reflect the alert on the screen of the vehicle.</p>

<h2 id="nonf">5. Nonfunctional Requirements</h2>
<h3 id="perf">Performance Requirements</h3>
<p>The steps given below are to perform the implementation of the fatigue detection system.</p>
<h4>NORMALIZATION:</h4>
<p>The basic objective of normalization is to reduce redundancy which means that information is to be stored only once. Storing information several times leads to wastage of storage space and an increase in the total size of the data stored. If a database is not properly designed it can give rise to modification anomalies. Modification anomalies arise when data is added to, changed or deleted from a database table. Similarly, in traditional databases as well as improperly designed relational databases, data redundancy can be a problem. These can be eliminated by normalizing a database. Normalization is the process of breaking down a table into smaller tables. So that each table deals with a single theme. There are three different kinds of modifications of anomalies and formulated the first, second and third normal forms (1NF, 2NF, 3NF) is considered sufficient for most practical purposes. It should be considered only after a thorough analysis and complete understanding of its implications. The necessity of such a process can be discussed in the future.</p>
<h3 id="safety">Safety Requirements</h3>
<p>Functional safety is the correct operation of the system in response to its inputs. When functional safety has been met, that system has eliminated all unacceptable risks and create no threat of injury to occupants. This means such a failure in our system can be fatal.
In our system data is too valuable to lose so we need to provide reliable data storage to ensure data integrity and effectiveness so that the data will not abort the system that has been damaged or lost. The most common way to provide the reliability of data is to create the memory image, in different physical hardware for data backup, update data in the different image on the need of update. But there are two defects in this way, you first need to double the storage capacity(which is quite costly), followed by the writing of data loss need more time.
</p>
<h3 id="sec">Security Requirements</h3>
<p>The security can be customized to the needs of the device. </p>
<h3 id="quality">Software Quality Attributes</h3>
<p>

* AVAILABILITY: The system should be available to the user whenever the car is running.
* ACCURACY 
* FUNCTIONALITY
* PORTABILITY: The system is based on image processing; therefore, external factors should be considered.
* MAINTAINABILITY
* USABILITY: The system should detect and alarm a fatigued user.
</p>