
# **Fatigue Detection** 

## Contents
1. <a href="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/Literature-Review#abstract">Abstract</a></li>
2. <a href="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/Literature-Review#introduction">Introduction</a></li>
3. <a href="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/Literature-Review#fecerec">Face Recognition</a></li>
   3.1.<a href="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/Literature-Review#whatis">What is Face Recognition?</a><br/>
   3.2.<a href="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/Literature-Review#areas"> Areas Where Facial Recognition Is Used</a><br/> 
   3.5.<a href="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/Literature-Review#benefits">Benefits of Facial Recognition Systems</a><br/>
3.5.<a href="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/Literature-Review#algorithms">Some Examples of Face Recognition Algorithms</a><br/>
4. <a href="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/Literature-Review#fatig">How to Detect Fatigue Symptoms</a></li>
 4.1.<a href="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/Literature-Review#fatigdriver">Detecting the symptoms of fatigue with Driver Behavioral Measures</a></li>
 4.2.<a href="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/Literature-Review#fatigcar">Detecting the symptoms of fatigue with Driver Vehicle-Based Measures</a></li>
5. <a href="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Fatigue-Detection/wiki/Literature-Review#references">References</a></li>


<h2 id="abstract">Abstract</h3>
<p>  In recent years, road accidents have increased significantly. Driver fatigue is one of the major cause of these traffic accidents. Accidents involving sleepy drivers tend to be particularly serious since the sleepy driver doesn’t have a quick enough reaction time, and is too slow to attempt to avoid an accident. Due to these situations, giving drivers early warning that they need to take a break is vital for safe travel. Therefore, there is a need for a system to measure the fatigue level of driver and alert him when he/she feels drowsy to avoid accidents[1] </p>

<p>  Automatic vision-based driver fatigue recognition is one of the most prospective commercial applications based on facial expression analysis technology. Deriving an effective face location from original driver face images is a vital step for successful fatigue facial expression recognition.[2]</p>
 

<h2 id="introduction">Introduction</h3>

<p>  According to TÜİK, at the end of the December of 2018, there are 22 million vehicles registered in Turkey, 54.2% automobie, 16.4% vans, 14% motorcycle, 8.3% tractors, 3.7% trucks, 2.1% minibuses, 1% buses and 0.3% constituted special purpose vehicles.Over the years vehicle numbers increased steadily as you see down below<\p>
<p align="center">
<img src="https://user-images.githubusercontent.com/48918029/67710772-a7c99d80-f9d1-11e9-8828-972517251c67.png" alt="">
<br>
Figure 1 - Total Vehicle Numbers in Turkey
<\p>
<p>
Rapid increase of vehicles in traffic cause increase of accidents that take place in our country. People who are responsible from these accidents 89.5% are the drivers. One of the main cause of these accidents is fatigue driving.
<\p>

<p>
There are some already made fatigue detection systems based on lane position, steering wheel movements, pedal use and brain signals (by using sensor attached to skin). They are for analyzing behavior of the driver on the road.Also another type of fatigue detection system that is based on face recognition which depends on analyzing the gestures of the driver. It is for detecting symptoms listed below;
<\p>

* blinking frequency
* yawn detection
* head nod
* fixed gaze

<p>
If any of these symptoms are detected frequently, system will alert the driver. When drivers are fatigued, their alertness level and response time reduces which can cause an accident. 
<\p>
<p>
In our report we will be focusing on how to detect fatigue levels of the drivers and warn them based on its results .In our system we will use image processing, machine learning and statistics in necessary areas.
<\p>

<h2 id="facerec">Face Recognition</h3>

<h3 id="whatis">What is Face Recognition?</h2>
<p>Facial recognition system is a technology that can identify or verify a person from a digital image or video etc. As compared with other biometrics systems using fingerprint and iris etc. face recognition has distinctive advantages because of its non-contact process. The images can be caught from a distance without any necessary interaction with the person. These systems became very popular in recent years. The facial recognition market is expected to grow to $7.7 billion in 2022 from $4 billion in 2017. That’s because facial recognition has all kinds of commercial applications. It can be used for everything from surveillance to marketing.[3]</p>

<h3 id="areas">Areas Where Facial Recognition Is Used</h2>
<p>Facial Recognition systems have very wide range of usage area. Some of these areas can be listed as follows:

 - Mobile phone manufacturers, such as Apple, for consumer security.
 - Government at airports, via The Department of Homeland Security, to identify individuals who may overstay their visas.
 - Law enforcement through collecting mugshots to compare against databases from local, state, and federal resources.
 - Social media, such as Facebook, to tag individuals in photographs.
 - Business security, as businesses can use facial recognition for entry to their buildings.
 - Marketing, where marketers can use facial recognition to determine age, gender and ethnicity to target specific audiences. [4]</p>

<h3 id="benefits">Benefits of Facial Recognition Systems</h2>
<p>We have mentioned that facial recognition systems are used in many areas. These uses also give us many benefits. These can be listed as follows:
<\p>
<p>
<lu>
    <li>No need to physically contact a device for authentication-compared to other contact-based biometric authentication techniques such as fingerprint scanners, which may not work properly if there is dirt on a person’s hand.</li>
    <li>Improved level of security.</li>
    <li>Requires less processing compared to other biometric authentication techniques.</li>
    <li>Easy to integrate with existing security features.</li>
    <li>Accuracy of readings has improved over time.</li>
    <li>Can be used to help automate authentication.[4]</li>
</lu>
<\p>

<h3 id="algorithms">Some Examples of Face Recognition Algorithms</h2>

<p>This section contains information about facial recognition algorithms that is used for fatigue detection<\p>

**Hidden Markov Model**
<p>
Classifying driving state at each time slice separately from it in before and after time slices obviously has less meaning. Therefore, a dynamic fatigue detection model based on Hidden Markov Model (HMM) is proposed in this part. 
Driver fatigue can be estimated by this model in a probabilistic way using various physiological and contextual information. Electroencephalogram (EEG), Electromyogram (EMG), and respiration signals were simultaneously recorded by wearable sensors and sent to computer by Bluetooth during the real driving. From these physiological information, fatigue likelihood can be achieved using kernel distribution estimate at different time sections. Contextual information offered by specific environmental factors were used as prior of fatigue. As time proceeds, the posterior of fatigue can be obtained dynamically by this HMM-based fatigue recognition method.[5]
<\p>

**Active Appearance Model**
<p>
The driver fatigue is measured using single mean using eyecondition, and head gesture which are the critical factors of fatigue. The face is detected using an AdaBoos algorithm, and then the head gesture is also identified. The eye’s close and open state is detected using active appearance model before the driver fatigue is recognized using PERCLOS. The dynamic and fast method is used for real-time detection. The landmarks used in fatigue detection is improved with Active Appearance model (AAM) by using AdaBoost with CART and helps to reduce extra information from facial features. The accuracy of fatigue detection system and the ability of AAM is improved by using Gabor filter.AAMs are basically statistical models of shape and appearance.  In a nutshell, mean shape and appearance of a dataset and their principal modes of variation are extracted during the training phase. Then, they are used to fit new unseen samples by a combination of mean and deviation seen during the training.[6]
<\p>

**Procedural Content Generation**
<p>
Procedural Content Generation (PCG) is the automation of media production. This media can be anything a human would usually author, such as poetry, paintings,music, architectural drawings or film PCG algorithm is one that either generates a large amount of content for a small investment of input data, or one that adds structure to random noise.[7]
<\p>

**Linde, Buzo and Gray**
<p>
LBG was proposed in 1980. Its original name was Generalized Lloyd Algorithm (GLA) because it extended the Lloyd's technique  from mono- to kdimensional cases. The name LBG comes from the initials of its authors: Linde, Buzo and Gray. It is an algorithm that at every iteration, generates a quantizer whose MQE is less than or equal to the previous one.
This is obtained by a process where the two main necessary conditions for a quantizer to be optimum are alternatively obtained. These two conditions are the Nearest Neighbor Condition (NNC) and the Centroid Condition (CC).[8]
<\p>
<h2 id="fatig">How to Detect Fatigue Symptoms</h2>
<h3 id="fatigdriver">Detecting the symptoms of fatigue with Driver Behavioral Measures</h3>
<p>Fatigue is a term used to describe an overall feeling of lack of energy. Fatigue is also known as tiredness, reduced energy, physical or mental exhaustion, or lack of motivation. Causes of fatigue can be psychological, physiological, and physical.There some warning signs that seen on fatigued person.
<\p>

* Tired eyes
* Tired legs
* Whole-body tiredness
* Stiff shoulders
* Trouble concentrating
* Weakness or malaise
* Boredom or lack of motivation
* Exhaustion, even after sleeping
* Irritability
* Nervousness, anxiety, or impatience

<h3 id="fatigcar">Detecting the symptoms of fatigue with Vehicle-Based Measures</h3> 
<p>
Other than drivers apperance we can measure the fatigue based on the driving performance which forms on the way they control the vehicle. These measures include steering wheel movement(SWM), speed variability and standard deviation of lateral position [5-8]. Car manufacturers such as Mercedes (MERCEDES Attention Assist™) [9] and Volvo (Driver Alert Control) [10] use this technique to evaluate driver drowsiness.
These symptoms usually occur during the later stage of fatigue.Furthermore, these measures are highly dependent upon road geometry and are effective in a limited range of conditions. When exposed to real environments with substantial
variation, these systems often fail to function effectively [11,12].
<\p>
<h2 id="references">References</h2>
<p>
[1]<a href="https://www.researchgate.net/publication/319895202_An_Improved_Fatigue_Detection_System_Based_on_Behavioral_Characteristics_of_Driver">An Improved Fatigue Detection System Based on Behavioral Characteristics of Driver</a>
<br>
<br>
[2]<a href="https://www.sciencedirect.com/science/article/pii/S0030402615009523?via%3Dihub">https://www.sciencedirect.com/science/article/pii/S0030402615009523?via%3Dihub</a>
<br>
<br>
[3]<a href="https://us.norton.com/internetsecurity-iot-how-facial-recognition-software-works.html">https://us.norton.com/internetsecurity-iot-how-facial-recognition-software-works.html</a>
<br>
<br>
[4]<a href="https://searchenterpriseai.techtarget.com/definition/facial-recognition">https://searchenterpriseai.techtarget.com/definition/facial-recognition</a>
<br>
<br>
[5]<a href="https://www.researchgate.net/publication/304456168_Dynamic_Driver_Fatigue_Detection_Using_Hidden_Markov_Model_in_Real_Driving_Condition ">https://www.researchgate.net/publication/304456168_Dynamic_Driver_Fatigue_Detection_Using_Hidden_Markov_Model_in_Real_Driving_Condition </a>
<br>
<br>
[6]<a href="https://www.cs.cmu.edu/~efros/courses/LBMV07/Papers/cootes-eccv-98.pdf">https://www.cs.cmu.edu/~efros/courses/LBMV07/Papers/cootes-eccv-98.pdf</a>
<br>
<br>
[7]<a href="https://pdfs.semanticscholar.org/892f/a8cadedc265d41dd4d0680274fc7c9afa536.pdf">https://pdfs.semanticscholar.org/892f/a8cadedc265d41dd4d0680274fc7c9afa536.pdf</a>
<br>
<br>
[8]<a href="http://pcg.wikidot.com/category-pcg-algorithms">http://pcg.wikidot.com/category-pcg-algorithms</a>
<br>
<br>
[9]<a href="https://link.springer.com/chapter/10.1007/BFb0098220">https://link.springer.com/chapter/10.1007/BFb0098220</a>
<br>
<br>
[10]Tunçer, O.; Güvenç, L.; Co¸skun, F. Vision based lane keeping assistance control triggered by a driver
inattention monitor. In Proceedings of the International Conference on Systems Man and Cybernetics (SMC),
Istanbul, Turkey, 10–13 October 2010.
<br>
<br>
[11] Sayed, R.; Eskandarian, A. Unobtrusive drowsiness detection by neural network learning of driver steering.
J. Automob. Eng. 2001, 215, 969–975. [CrossRef]
Sensors 2017, 17, 1991 14 of 16.
<br>
<br>
[12] Pomerleau, D. RALPH: Rapidly adapting lateral position handler. In Proceedings of the Intelligent Vehicles’
Symposium, Detroit, MI, USA, 25–26 September 1995.
<br>
<br>
[13] Thiffault, P.; Bergeron, J. Monotony of road environment and driver fatigue: A simulator study.
Accid. Anal. Prev. 2003, 35, 381–391. [CrossRef]
<br>
<br>
[14]Mbusa, “Attention Assist - Vehicle Safety
Video — Mercedes-Benz.” [Online].<a href="https://www.mbusa.com/mercedes/technology/videos/detail/titlesafety/videoId-710835ab8d127410VgnVCM100000ccec1e35RCRD"> Available</a>
<br>
<br>
[15]VolvoCars, “Volvo Cars Support.” [Online].<a href="https://support.volvocars.com/enCA/cars/Pages/owners-manual.aspx?mc=v526t8hbat&my=
2016&sw=15w46&article=2212bb11e5e1c274c0a8015154096fb6">Available</a>
<br>
<br>
[16] Vural, E. Video-based detection of driver fatigue. Ph.D. Thesis, Sabanci University, Istanbul, Turkey, 2009.
<br>
<br>
[17] Khushaba, R.N.; Kodagoda, S.; Lal, S.; Dissanayake, G. Intelligent driver drowsiness detection system using
Uncorrelated Fuzzy Locality Preserving Analysis. In Proceedings of the Intelligent Robots and Systems
(IROS) Conference, San Francisco, CA, USA, 25–30 September 2011<\p>