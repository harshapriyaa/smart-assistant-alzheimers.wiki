<br><h1 align="center"> Smart Assistant for Alzheimer’s Patients</h1><br>




***

## 📚  ABSTRACT

Being contextually aware refers to the adaptability of an application based on the circumstances it encounters and how it reacts to them. This concept can be employed in various sectors like education, manufacturing, healthcare, and finance. Currently, the population of the elderly in our society is increasing steadily. This is due to the increase in chronic diseases, living conditions, and dietary habits. For the purpose of their safety, we need a context-aware system to monitor their health status and remind them to take their medicines on time. Caregivers should be aware of their location and vitals, along with emergency alerts when in danger. Hence a system is developed with a wearable device and a medicine box that will help in locating the user, monitoring their status, communicating with the doctor or caregiver, and storing user data in the cloud. This ensures the complete safety of the user at all times.

## :pencil: PROBLEM STATEMENT

Alzheimer's disease affects over one million individuals in India each year, and in this day and age, when families are becoming more nuclear, people should be able to care for themselves.
While the weakening of eyesight is common 2 among 3 elder people. 
Patients should be able to track and schedule their medications, operate the door in a systematic manner, contact emergency services, and keep track of their health issues all in one place, allowing them to stay on track with an incurable disease.

The eldercare market in India today stands at an enormous $1.5 billion catering to anything from adult diapers to diagnostic and medical services, from senior citizens residential complexes and security devices to hospice care. India is poised as the country with the maximum youth population in the world. Directly proportional to youth is the old population. The technology boom and a globalised world opened a plethora of opportunities for people the world over, India was in a bright spot. Literacy and employability rate became much better than ever before, spoiling the Indian youth for options and opportunities.

## :pencil: SOLUTION

Our system will use sensor enabled medical devices to collect vital data such as pulse rate and body temperature from wearable device and sensors located within user’s home and automatically send the results to a personal health database,then to the monitoring service. The doctor can keep track on the patient’s health condition. 
We will keep track of user’s location with the help of the GPS module. An alert would be sent to the caregiver when the user steps out of house and the close contact would also be notified when an abnormality in the health is observed . A notification would be sent to the doctor if the health vitals of patient deviates when he is outside. Health vitals of the user is tracked with the wearable device worn by the user. Frequent monitoring of the health vitals and uploading the same to the cloud would give a clear view to the user’s health to the doctor in case of an emergency. 
When the user comes near the medicine box he will get the medicine recommendation based on the time and the current health condition.

The Arduino UNO will be connected to other components including , geospatial technologies such as GPS for tracking the location of the user and updating the location frequently to the cloud. Also, if the user is moving away from the house, a threshold of 50 meters will be set , beyond which a notification will be sent to the caregiver or a close relative .Other sensors connected to the microcontroller include the pulse sensor and the glucometer which will keep a track of the regular health conditions of the person by sensing the data and uploading to the cloud . If any abnormalities in the health is traced, i.e, if the sensed data is beyond the normal range, the caregiver will be given a call and also the relatives will be notified. If an emergency situation arises , for example, if the person faints, the family doctor will be transferred a call to. A lock system for emergency help that allows trusted contacts to check on the patient is also installed.


## :pencil: UNIQUENESS

* The complete system is automated with real time and provides immediate response if anything is wrong with the patient.
* It is contextually aware of its surrounding.
* It has smart lock feature which can be used in case of extreme emergency by the neighbour to rescue the patient.
* It takes care of all the real world situations like wifi unavailability and hardware faults.
* It is a real time system with a real time database which will store data generated from the sensors in the watch and medicine box.
* It is useful for safety of patient whether he is inside the house or outside the house. It gives well rounded protection with the support from the doctor, ambulance and the immediate neighbours.

## :pencil: IMPLEMENTATION PLAN

* The system will consist of  a smart wearable watch, a medicine box and a smart lock. Each of these will be designed separately and then integrated into the complete structure.
* The schematic circuit for medicine box, the wearable device and the smart lock are implemented using arduino and various health sensors.
* The system is modelled to take care of all unexpected situations like power cut, unavailable wifi, unavailable bluetooth, faulty sensor, low battery and other hardware constraints and errors. The system will effectively handle all these real world scenarios and give the best experience to the user.
* The final system will be tested in real world to find any errors which were neglected and it will be incorporated in the system.   

## :pencil: CURRENT STATUS

**Completed work:**
* Formulation of Idea
* Check for drawbacks 
* Related literature survey
* Checking patent databases for existing work
* Schematic circuit diagram for wearable device
**Next Step:**
* Schematic circuit diagram for medicine box and lock system


## :pencil: TECHNOLOGIES and COMPONENTS TO BE USED :

1. GPS Module - Location tracking
1. Pulse Sensor - BPM monitoring
1. Glucose Sensor - Blood sugar level monitoring
1. PIR Sensor - Detects nearby motion
1. Bluetooth Module - Connection with other devices
1. Wifi Module - Upload sensor data to the cloud
1. Firebase Cloud Services - Stores data
1. LEDs and Microcontrollers
1. Piezo sensor - Alerts the user in case of health abnormalcy

## _References_

https://www.sciencedirect.com/science/article/pii/S0957417413005174<br>
https://www.researchgate.net/publication/241260819_Context_Aware_Healthcare_Application<br>
https://ieeexplore.ieee.org/abstract/document/4462974<br>
https://content.iospress.com/articles/journal-of-ambient-intelligence-and-smart-environments/ais052<br>
https://slejournal.springeropen.com/articles/10.1186/s40561-017-0043-9<br>
https://www3.nd.edu/~cpoellab/teaching/cse40816_fall11/papers/TD05.pdf. 



