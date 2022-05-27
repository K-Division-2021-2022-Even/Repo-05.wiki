
## 4.1 Establishing functions
|sr.no|Functions from user perspective|functions from designer|
|-----|-------------------------------|-----------------------|
|01|Automatic door opening|Scan the card|
|  |                      |Verify card|
|  |                      |opens the door|
|02|automatic light turn on|sense human interference|
|  |            |light turns  on|
|03|automatic fan turn on|sense human interference|
|  |            |fan turns on|
|04|theft detection system|detect the entry of unknown user|
|  |   |gives notification|
|05|garage door|sense vehicle|
|  | |opens door|
|06|Camera security|sense human interference|
|  | |sets the camera angle|
|  | |start recording|

## 4.2 Function tree
 
![Screenshot (2)](https://user-images.githubusercontent.com/105001768/170184869-9d804704-7925-4166-a9fd-84a82aea6d5b.png)






























## 4.3 Marphological tree
|sr.no|functions/subfunctions|mean1|mean2|mean3|mean4|
|-----|----------------------|-----|-----|-----|-----|
|01|Locking mechanasim|![image](https://user-images.githubusercontent.com/105001768/168865925-3cf97049-a68e-4093-8cbb-f349b017d2eb.png)Remote control|![image](https://user-images.githubusercontent.com/105001768/168863241-770ce659-588e-4216-9027-b72ca93f644b.png)Finger print |![image](https://user-images.githubusercontent.com/105001768/168863662-a15eaf9d-05be-4568-9b68-106f894009bd.png)<br>Password protected|![image](https://user-images.githubusercontent.com/105001768/170221165-43b1f2e0-d068-4eea-b37b-3d7aafa60e9f.png) RFID Tag|
|02|automatic light on|![image](https://user-images.githubusercontent.com/105001768/168867602-3d3c41ed-9013-4907-ac81-074c4124f2c5.png) PIR sensor|![image](https://user-images.githubusercontent.com/101003281/170532380-85764a22-db60-4e79-ac57-c96686efb0c7.png) switches|![image](https://user-images.githubusercontent.com/101003281/170532568-2fb3fc43-c41e-46a5-96b5-ef01290111ac.png)Remote control|![image](https://user-images.githubusercontent.com/105001768/168865410-3a1f1060-b9d4-4f76-9e0a-5a89ea2b09ba.png)Motion sensor|
|03|automatic fan on|![image](https://user-images.githubusercontent.com/105001768/168867232-d80a84c5-82ce-48ad-8b35-b24b9d202f73.png)PIR sensor|![image](https://user-images.githubusercontent.com/105001768/168865410-3a1f1060-b9d4-4f76-9e0a-5a89ea2b09ba.png)Motion sensor|![image](https://user-images.githubusercontent.com/101003281/170532347-f2758a4a-37a0-4331-8876-8fddd4d629d8.png) switches|![image](https://user-images.githubusercontent.com/101003281/170532596-2e6e3c37-2f4e-48b5-861d-22c541bfc69f.png)Remote control|
|04|security/theft detection|![image](https://user-images.githubusercontent.com/105001768/168869082-aadab076-2b78-4519-8a1a-de35cf83a5cd.png)laser sensor|![image](https://user-images.githubusercontent.com/105001768/168869527-dbba7236-d9c9-409b-b300-ed5eb2984fed.png)MAgnetic switches|![image](https://user-images.githubusercontent.com/105001768/168870215-c87ff7e5-f102-496c-ae7c-ac0c305f21c4.png)PI motion detector|![image](https://user-images.githubusercontent.com/105001768/168869746-3dbb17fb-81e2-4a96-a76a-927f10c00443.png)Ultrasonic detector|
|05|Automatic door opening|![image](https://user-images.githubusercontent.com/105001768/168865410-3a1f1060-b9d4-4f76-9e0a-5a89ea2b09ba.png)Motion sensor|![image](https://user-images.githubusercontent.com/105001768/168869746-3dbb17fb-81e2-4a96-a76a-927f10c00443.png)Ultrasonic detector|![image](https://user-images.githubusercontent.com/105001768/169348237-9031e41d-faba-4835-99aa-251f3be03e24.png)IR sensor|![image](https://user-images.githubusercontent.com/105001768/169348692-800597b7-5adf-4445-b319-ecc59ab784fb.png)MIcrowave sensor|
|06|Camera security|![image](https://user-images.githubusercontent.com/101003281/170531392-84b99528-e8b8-42b6-95b2-5e59f7701123.png) Camera detection|![image](https://user-images.githubusercontent.com/105001768/170622165-bc140c96-df78-4cfd-9e46-eac72246008d.png)Vibration sensor|![image](https://user-images.githubusercontent.com/101003281/170530921-b102949a-2260-44e5-8836-d13b4fbd75ad.png)Thermal detection|![image](https://user-images.githubusercontent.com/105001768/168869746-3dbb17fb-81e2-4a96-a76a-927f10c00443.png)Ultrasonic detector|
|07|Garage door opening|![image](https://user-images.githubusercontent.com/105001768/168865410-3a1f1060-b9d4-4f76-9e0a-5a89ea2b09ba.png)![image](https://user-images.githubusercontent.com/101003281/170530028-8470c7f5-b2cf-46cb-9a46-88f6417a394c.png)Motion sensor and belt mechanism |![image](https://user-images.githubusercontent.com/105001768/168869746-3dbb17fb-81e2-4a96-a76a-927f10c00443.png)![image](https://user-images.githubusercontent.com/101003281/170530627-bd9aba1d-4c20-4e0c-8791-bb997985621a.png)Ultrasonic detector + Pully system | ![image](https://user-images.githubusercontent.com/105001768/169348237-9031e41d-faba-4835-99aa-251f3be03e24.png)![image](https://user-images.githubusercontent.com/101003281/170529751-ca8fbfab-c84b-4b18-a14b-9bd22956b2b4.png) IR sensor+ chain mechanism|![image](https://user-images.githubusercontent.com/105001768/169348692-800597b7-5adf-4445-b319-ecc59ab784fb.png)![image](https://user-images.githubusercontent.com/105001768/170541352-8bf1ca41-9b8d-4d2a-bb36-6b0aaae5d71f.png)Microwave sensor+ Spur mechanism|



## Generated concepts
### Design 1
![20220525_133315](https://user-images.githubusercontent.com/105001768/170217920-597d805f-0a2e-43aa-9f05-3ae15b49d304.jpg)
![20220525_133329](https://user-images.githubusercontent.com/105001768/170217982-3db4d4a9-2988-462a-8d87-ae972e3c82fc.jpg)



### Design 2

![IMG_20220527_084908098_DOC](https://user-images.githubusercontent.com/105001768/170622850-49ed158f-4962-46ca-8e25-c26342ffc6a5.jpg)



### Design 3
![home automation](https://user-images.githubusercontent.com/105006056/170612423-848895b0-0094-47f8-85e4-c543209ec8aa.jpg)




   

### Design 4
![IMG_20220526_223821549](https://user-images.githubusercontent.com/105001768/170542003-088b230b-56c8-4139-a3ef-727e749aea39.jpg)































