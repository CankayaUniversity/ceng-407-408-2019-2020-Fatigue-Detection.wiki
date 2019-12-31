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
<li><a href="#const">Design and Implementation Constraints</a></li>
</ul>
</p>
<h3><a href="#reqS">3. Requirements Specification</a></h3>
<p>
<ul>
<li><a href="#req">External Interface Requirements</a></li>
<li><a href="#funct">Functional Requirements</a></li>
<li><a href="#perf">Performance Requirements</a></li>
<li><a href="#ssa">Software System Attributes</a></li>
</ul>
</p>

<h2 id="intro">1. Introduction</h2>
<h3 id="purpose">Purpose</h3>
<p>This document is a Software Requirement Specification (SRS) for a fatigue detection system that we will work on. In recent years, road accidents have increased significantly. One of the major reasons for these accidents, as reported is driver fatigue. Accidents involving sleepy drivers tend to be particularly serious since the sleepy driver doesn't have a quick enough reaction time. Therefore, there is a need for a system to measure the fatigue level of the driver and alert him when he/she feels drowsy to avoid accidents. The aim of our project is to detect the user 's face and observe the change in facial characteristics to prevent any accidents caused by fatigue driving. The features described below are used to monitor the level of fatigue. One of the most important features is that it warns drivers that they need to take an early break.  [1]
</p>
<h3 id="scope">Scope of Project</h3>
<p>At the beginning of the project, our aim is to minimize traffic accidents. We know that fatigue has a major impact on the occurrence of accidents. In order to prevent these accidents, we aimed to create a system that stimulates fatigue to a certain level.</p>
<p>We will thoroughly examine the differences in the users’ face and eyes constantly and, we will consider road lanes too. The researches show that the proximity of the user to the lanes on the road is an important factor. Deviations will have a great effect on fatigue warnings. Because as the fatigue level of the users’ increases, their attention and concentration on the road will decrease.</p>
<p>We will develop our project by adding new ideas parallel to our consultant considering face, eye and road control. Our document research and previously developed projects will help us to use new ideas and methods.</p>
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
<td>Software Requirements Specification (SRS)</td>
<td>A document that completely describes all of the functions of a proposed system and the constraints under which it must operate. For example, this document.</td>
</tr>
<tr>
<td>Symptom</td>
<td>A physical or mental feature is regarded as indicating a condition of disease, particularly such a feature that is apparent to the patient.</td>
</tr>
</tbody>
</table>

<h3 id="ref">References</h3>
[1]<a href="https://www.researchgate.net/publication/319895202_An_Improved_Fatigue_Detection_System_Based_on_Behavioral_Characteristics_of_Driver" rel="nofollow">An Improved Fatigue Detection System Based on Behavioral Characteristics of Driver</a>
<br>
<br>
<a href="http://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/10/SRS_Simulacrum_2ndEd.pdf">http://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/10/SRS_Simulacrum_2ndEd.pdf</a>

<h3 id="overview">Overview of Document</h3>
<p>This document has three main parts. The first part, “Introduction” explains the main purpose, scope, glossary, references of this project. The second part, “Overall Description” contains the product perspective, features, user characteristics, and constraints. In the third part, “Requirements Specification” contains external interface requirements, functional requirements, performance requirements and software system attributes.</p>

<h2 id="overall">2. Overall Description</h2>
<h3 id="perspective">Product Perspective</h3>
<p>The fatigue detection system will process the images of the user and generate a result based on both user behavioral measures and vehicle-based measures. Users’ behavioral measures can be tired and closing eyes, constant yawning, trouble concentrating, etc. Vehicle-based measures can be an unsafe lane change. Using these measurements, the system will produce a result and according to that result, the system will alert the user if s/he needs to take a break or not.</p>
<h3 id="feature">Product Features</h3>
<p>The fatigue detection system will constantly measure the behaviors that we have mentioned above. The system will measure any data that can lead to increased fatigue levels. According to these results, the system will alert the user.</p>
<h3 id="charact">User Characteristics</h3>
<p>The user does not need any skill or knowledge to use the fatigue detection system. The system constantly measures the behaviors that we have mentioned, and it automatically alerts the user if necessary. The system cannot be activated or deactivated manually; it runs as the engine of the car runs.</p>

<h3 id="const">Design and Implementation Constraints</h3>
1. <u>Hardware limitations</u>
<p>The fatigue detection system should have two cameras. (Camera 1: Will be used for monitoring drivers’ behavior, Camera 2: Will be used for lane tracking.)</p>
2. <u>Parallel operation</u>
<p>The fatigue detection system will take input from both camera 1 and camera 2. These cameras should work parallel in order to provide a solid result.</p>

<h2 id="reqS">3. Requirements Specification</h2>
<h3 id="req">External Interface Requirements</h3>
<h4>User Interfaces</h4>
<p>Since the fatigue detection system does not require sign up or login options, when the system starts working the main screen should pop up. This main screen will contain different kinds of information. These can be described as:</p>
<ul>
<li>The user can select which algorithm can be used for fatigue detection</li>
<li>The parameters will be adjustable </li>
<li>The screen will show which algorithm is running,</li>
<li>What parameters are used while the algorithm running,</li>
<li>When the input is given to the system, what outputs are obtained from this input</li>
</ul>
<h4>Hardware Interfaces</h4>
To be able to obtain inputs in this system the user will need two different cameras:
<ul>
<li>Camera 1: It will be used for monitoring drivers' behavior.</li>
<li>Camera 2: It will be used for lane tracking.</li>
</ul>

<h4>Software Interfaces</h4>
The machine that will be used for this fatigue detection system should have these libraries: 
<ul>
<li>OpenCV</li>
<li>Scikit Learn</li>
<li>TensorFlow/Keras</li>
</ul>

<h4>Communications Interfaces</h4>
<p>This fatigue detection system does not require any internet connection.</p>
<h3 id="funct">Functional Requirements</h3>
<p>The system will run when the user starts the car. If the face detection camera can recognize users’ face, the system will process the images and it will compare the results as time goes by. Since there are two cameras, the system will interact with both and the system will combine the data obtained from both cameras. If multiple symptoms occur, the system will give alert to the user after the analyze of the symptoms. However, only one of the symptoms occurs the system will decide whether that symptom is important or not. According to these results, the system will determine fatigue level and it may give an alert if the symptom is important.</p>
<h3 id="perf">Performance Requirements</h3>
<p>The steps given below are to perform the implementation of the fatigue detection system.</p>
<b>Normalization</b>
<p>The basic objective of normalization is to reduce redundancy which means that information is to be stored only once. Storing information several times leads to wastage of storage space and an increase in the total size of the data stored. If a database is not properly designed, it can give rise to modification anomalies. Modification anomalies arise when data is added to, changed or deleted from a database table. Similarly, in traditional databases as well as improperly designed relational databases, data redundancy can be a problem. These can be eliminated by normalizing a database. Normalization is the process of breaking down a table into smaller tables. So that each table deals with a single theme. There are three different kinds of modifications of anomalies and formulated the first, second and third normal forms (1NF, 2NF, 3NF) is considered sufficient for most practical purposes. It should be considered only after a thorough analysis and complete understanding of its implications. The necessity of such a process can be discussed in the future.</p>
<h3 id="safety">Safety Requirements</h3>
<p>Functional safety is the correct operation of the system in response to its inputs. When functional safety has been met, that system has eliminated all unacceptable risks and create no threat of injury to occupants. This means such a failure in our system can be fatal.
In our system data is too valuable to lose so we need to provide reliable data storage to ensure data integrity and effectiveness so that the data will not abort the system that has been damaged or lost. The most common way to provide the reliability of data is to create the memory image, in different physical hardware for data backup, update data in the different image on the need of update. But there are two defects in this way, you first need to double the storage capacity(which is quite costly), followed by the writing of data loss need more time.
</p>
<h3 id="sec">Security Requirements</h3>
<p>The security can be customized to the needs of the device. </p>
<h3 id="ssa">Software Quality Attributes</h3>
<ul>
<li>Accuracy: The fatigue detection system should be able to know the difference between a fatigued driver and a normal driver.</li>
<li>Functionality: This system will work as intended and detect a certain level of fatigued drivers.</li>
<li>Portability: If this system will be used in a real car, this fatigue detection system should be adjusted according to the new operating system.</li>
<ul>
