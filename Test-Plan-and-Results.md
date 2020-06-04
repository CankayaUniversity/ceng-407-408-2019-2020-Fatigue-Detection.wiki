# 1. Introduction
### Version Control
<table>
<tbody>
<tr>
<td>Version No</td>
<td>Description of Changes</td>
<td>Date</td>
</tr>
<tr>
<td>1.0</td>
<td>First Version</td>
<td>Apr 24, 2020</td>
</tr>
<tr>
<td>2.0</td>
<td>Second Version</td>
<td>May 28, 2020</td>
</tr>
</tbody>
</table>
<h3>Overview</h3> 
<p>Designed system does not require any GUI but for testing the system a user interface needed which we will call it the testing interface. Detecting the user’s facial movements is fatal our system which means we will need the individuate the mouth, eyes and the entire face.</p>
<h3>Scope</h3>
<p>This document will include the test cases that we will consider in Fatigue Detection system. </p>
<h3>Terminology</h3>

<table>
<tbody>
<tr>
<td>Acronym</td>
<td>Definition</td>
</tr>
<tr>
<td>GUI</td>
<td>Graphical User Interface</td>
</tr>
<tr>
<td>UI</td>
<td>User Interface</td>
</tr>
</tbody>
</table>

# 2. Features To Be Tested
<p>This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.</p>
<h2>Face Detection (FD)</h2>
<p>Face detection has a major impact in this system. According to detection of users’ face, the system will be able to detect other symptoms.</p>

<h2>Eye Detection (ED)</h2>
<p>Frequently eye blinking is an important symptom for this system. Detecting the eyes will provide serious data to the system.</p>

<h2>Mouth Detection (MD)</h2>
<p>Yawning is one of the most important symptoms to be able to detect yawning, firstly the system should detect mouth of the user.</p>

<h2>Road Lane Detection (RLD)</h2>
<p>To understand the behavior of user, we will also consider lane tracking. This will provide more information to the system aside with other symptoms.</p>

<h2>Test Interface (TI)</h2>
<p>This interface will contain different parameters, buttons and it will show the current images of both cameras in the car. We will also test this interface.</p>

# 3. Item Pass/Fail Criteria
<p>With the dataset that we have, we will test specific images, videos for the detection of the features that we mentioned above. We will test our code and if the accuracy is higher than 85%, we will accept it.</p>

<h2>Exit Criteria</h2>
<ul>
<li>100% of the test cases are executed</li>
<li>85% of the test cases passed</li>
<li>All High and Medium Priority test cases passed</li>
</ul>

# 4. References
https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/SoftwareDesign-Document 
https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/SoftwareRequirements-Specification 

# 5. Test Design Specifications
<h2>Test Interface (TI)</h2>
<h3>Subfeatures to be tested</h3>
<ul>
<li><b>Camera Switch Button (TI.Cam.Swc.But)</b></li>
<p>Tester can switch between the two cameras (one for users’ facial movements control, other one is for road lanes) by selecting the camera button.</p>
<li><b>Fatigue Result (TI.Fat.Res)</b></li>
<p>This system measures fatigue level of the user. To measure the fatigue level, the system needs above features to work. According to these measures, the system will calculate the fatigue level and alert the user if it is too high.</p>
<li><b>Exit Button (TI.Exit)</b></li>
</ul>
<h3>Test Cases</h3>
<table>
<tbody>
<tr>
<td>TC ID</td>
<td>Requirements</td>
<td>Priority</td>
<td>Scenario Description</td>
</tr>
<tr>
<td>TI.Cam.Swc.But</td>
<td>6.3.1</td>
<td>M</td>
<td>For accessing to the cameras</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>6.3.1</td>
<td>H</td>
<td>Detect signs of fatigue and then warn if the result is positive(which means user is fatigued).</td>
</tr>
<tr>
<td>TI.Exit</td>
<td>6.3.1</td>
<td>L</td>
<td>Exit testing interface.</td>
</tr>
</tbody>
</table>
<h1>6. Detailed Test Cases</h1>
<h2>TI.Cam.Swc.But</h2>
<img src="https://user-images.githubusercontent.com/38735984/83734298-78f66280-a657-11ea-97f0-d9866681db8a.png">
<h2>TI.Fat.But</h2>
<img src="https://user-images.githubusercontent.com/38735984/83734884-426d1780-a658-11ea-945f-80e77748e662.png">
<h2>TI.Exit</h2>
<img src="https://user-images.githubusercontent.com/38735984/83734930-53b62400-a658-11ea-9f42-97c4e2409006.png">
<h1>7. Test Results</h1>
<h2>Individual Test Results </h2>
<table>
<tbody>
<tr>
<td>TC ID</td>
<td>Priority</td>
<td>Date Run</td>
<td>Run By</td>
<td>Result</td>
<td>Explanation</td>
</tr>
<tr>
<td>TI.Cam.Swc.But</td>
<td>M</td>
<td>15.04.2020</td>
<td>Berkay Ekebaş</td>
<td>Fail</td>
<td>Input Error</td>
</tr>
<tr>
<td>TI.Cam.Swc.But</td>
<td>M</td>
<td>16.04.2020</td>
<td>Berkay Ekebaş</td>
<td>Pass</td>
<td></td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>25.04.2020</td>
<td>Damla Ebru Parlak</td>
<td>Fail</td>
<td>The system failed to start</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>1.05.2020</td>
<td>Damla Ebru Parlak</td>
<td>Fail</td>
<td>Algorithm errors</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>6.05.2020</td>
<td>İrem Kaymakçılar</td>
<td>Fail</td>
<td>Algorithm errors</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>7.05.2020</td>
<td>Damla Ebru Parlak</td>
<td>Fail</td>
<td>Algorithm errors</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>11.05.2020</td>
<td>İrem Kaymakçılar</td>
<td>Fail</td>
<td>Algorithm errors</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>12.05.2020</td>
<td>Damla Ebru Parlak</td>
<td>Fail</td>
<td>Symptom detection error</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>14.05.2020</td>
<td>Berkay Ekebaş</td>
<td>Fail</td>
<td>Symptom detection error</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>15.05.2020</td>
<td>İrem Kaymakçılar</td>
<td>Fail</td>
<td>Symptom detection error</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>17.05.2020</td>
<td>Damla Ebru Parlak</td>
<td>Fail</td>
<td>Accuracy lower than expected (85%)</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>19.05.2020</td>
<td>Berkay Ekebaş</td>
<td>Fail</td>
<td>Accuracy lower than expected (85%)</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>20.05.2020</td>
<td>Damla Ebru Parlak</td>
<td>Fail</td>
<td>Accuracy lower than expected (85%)</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>20.05.2020</td>
<td>İrem Kaymakçılar</td>
<td>Fail</td>
<td>Accuracy lower than expected (85%)</td>
</tr>
<tr>
<td>TI.Fat.Res</td>
<td>H</td>
<td>18.04.2020</td>
<td>Berkay Ekebaş</td>
<td>Pass</td>
<td></td>
</tr>
</tbody>
</table>

<h2>Summary of Test Results</h2>
<table>
<tbody>
<tr>
<td>Priority</td>
<td>Number of TC's</td>
<td>Executed</td>
<td>Passed</td>
</tr>
<tr>
<td>H</td>
<td>1</td>
<td>25</td>
<td>0</td>
</tr>
<tr>
<td>M</td>
<td>1</td>
<td>10</td>
<td>6</td>
</tr>
<tr>
<td>L</td>
<td>1</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>Total</td>
<td>3</td>
<td>45</td>
<td>16</td>
</tr>
</tbody>
</table>

<h2>Exit Criteria</h2>
<table>
<tbody>
<tr>
<td>Criteria</td>
<td>Met or Not</td>
</tr>
<tr>
<td>100% of the test cases are executed</td>
<td>Y</td>
</tr>
<tr>
<td>85% of the test cases passed</td>
<td>N</td>
</tr>
<tr>
<td>All High and Medium Priority test cases passed</td>
<td>N</td>
</tr>
</tbody>
</table>
<h2>Known Problems</h2>
<p>Fatigue definition can change from person to person and it is a very versatile issue. Therefore, there is no specific definition of “Fatigue”. Also, we can say that there are many anti thesis about this topic according to our researches. </p>

<h2>Conclusion</h2>
<p>It can be seen from the results that the expectations did not meet with reality. According to these test results, the product is not ready for use. On the other hand, this system is open to any kind of improvements.</p>
