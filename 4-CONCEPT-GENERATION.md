
## 4.1 Establishing functions
|sr.no| Functions from user perspective| Functions from designer|
|-----|-------------------------------|-----------------------|
|01|Automatic door opening| Scan the card|
|  |                      |Verify card|
|  |                      |Opens the door|
|02|Automatic light turn on| Sense human interference|
|  |            |Light turns  on|
|03|Automatic fan turn on| Sense human interference|
|  |            |Fan turns on|
|04|Theft detection system| Detect the entry of unknown user|
|  |   |Gives notification|
|05|Garage door| Sense vehicle|
|  | |Opens door|
|06|Camera security| Sense human interference|
|  | |Sets the camera angle|
|  | |Start recording|

## 4.2 Function tree
 
![Screenshot (2)](https://user-images.githubusercontent.com/105001768/170184869-9d804704-7925-4166-a9fd-84a82aea6d5b.png)






























## 4.3 Marphological tree
|Sr.no| Functions/Subfunctions|Mean1|Mean2|Mean3|Mean4|
|-----|----------------------|-----|-----|-----|-----|
|01|Locking mechanasim|![image](https://user-images.githubusercontent.com/105001768/168865925-3cf97049-a68e-4093-8cbb-f349b017d2eb.png)Remote control|![image](https://user-images.githubusercontent.com/105001768/168863241-770ce659-588e-4216-9027-b72ca93f644b.png)Finger print |![image](https://user-images.githubusercontent.com/105001768/168863662-a15eaf9d-05be-4568-9b68-106f894009bd.png)<br>Password protected|![image](https://user-images.githubusercontent.com/105001768/170221165-43b1f2e0-d068-4eea-b37b-3d7aafa60e9f.png) RFID Tag|
|02|Automatic light on|![image](https://user-images.githubusercontent.com/105001768/168867602-3d3c41ed-9013-4907-ac81-074c4124f2c5.png) PIR sensor|![image](https://user-images.githubusercontent.com/101003281/170532380-85764a22-db60-4e79-ac57-c96686efb0c7.png) switches|![image](https://user-images.githubusercontent.com/101003281/170532568-2fb3fc43-c41e-46a5-96b5-ef01290111ac.png)Remote control|![image](https://user-images.githubusercontent.com/105001768/168865410-3a1f1060-b9d4-4f76-9e0a-5a89ea2b09ba.png)Motion sensor|
|03|Automatic fan on|![image](https://user-images.githubusercontent.com/105001768/168867232-d80a84c5-82ce-48ad-8b35-b24b9d202f73.png)PIR sensor|![image](https://user-images.githubusercontent.com/105001768/168865410-3a1f1060-b9d4-4f76-9e0a-5a89ea2b09ba.png)Motion sensor|![image](https://user-images.githubusercontent.com/101003281/170532347-f2758a4a-37a0-4331-8876-8fddd4d629d8.png) switches|![image](https://user-images.githubusercontent.com/101003281/170532596-2e6e3c37-2f4e-48b5-861d-22c541bfc69f.png)Remote control|
|04|Security/Theft detection|![image](https://user-images.githubusercontent.com/105001768/168869082-aadab076-2b78-4519-8a1a-de35cf83a5cd.png)laser sensor|![image](https://user-images.githubusercontent.com/105001768/168869527-dbba7236-d9c9-409b-b300-ed5eb2984fed.png)MAgnetic switches|![image](https://user-images.githubusercontent.com/105001768/168870215-c87ff7e5-f102-496c-ae7c-ac0c305f21c4.png)PI motion detector|![image](https://user-images.githubusercontent.com/105001768/168869746-3dbb17fb-81e2-4a96-a76a-927f10c00443.png)Ultrasonic detector|
|05|Automatic door opening|![image](https://user-images.githubusercontent.com/105001768/168865410-3a1f1060-b9d4-4f76-9e0a-5a89ea2b09ba.png)Motion sensor|![image](https://user-images.githubusercontent.com/105001768/168869746-3dbb17fb-81e2-4a96-a76a-927f10c00443.png)Ultrasonic detector|![image](https://user-images.githubusercontent.com/105001768/169348237-9031e41d-faba-4835-99aa-251f3be03e24.png)IR sensor|![image](https://user-images.githubusercontent.com/105001768/169348692-800597b7-5adf-4445-b319-ecc59ab784fb.png)MIcrowave sensor|
|06|Camera security|![image](https://user-images.githubusercontent.com/101003281/170531392-84b99528-e8b8-42b6-95b2-5e59f7701123.png) Camera detection|![image](https://user-images.githubusercontent.com/105001768/170622165-bc140c96-df78-4cfd-9e46-eac72246008d.png)Vibration sensor|![image](https://user-images.githubusercontent.com/101003281/170530921-b102949a-2260-44e5-8836-d13b4fbd75ad.png)Thermal detection|![image](https://user-images.githubusercontent.com/105001768/168869746-3dbb17fb-81e2-4a96-a76a-927f10c00443.png)Ultrasonic detector|
|07|Garage door opening|![image](https://user-images.githubusercontent.com/105001768/168865410-3a1f1060-b9d4-4f76-9e0a-5a89ea2b09ba.png)![image](https://user-images.githubusercontent.com/101003281/170530028-8470c7f5-b2cf-46cb-9a46-88f6417a394c.png)Motion sensor and belt mechanism |![image](https://user-images.githubusercontent.com/105001768/168869746-3dbb17fb-81e2-4a96-a76a-927f10c00443.png)![image](https://user-images.githubusercontent.com/101003281/170530627-bd9aba1d-4c20-4e0c-8791-bb997985621a.png)Ultrasonic detector + Pully system | ![image](https://user-images.githubusercontent.com/105001768/169348237-9031e41d-faba-4835-99aa-251f3be03e24.png)![image](https://user-images.githubusercontent.com/101003281/170529751-ca8fbfab-c84b-4b18-a14b-9bd22956b2b4.png) IR sensor+ chain mechanism|![image](https://user-images.githubusercontent.com/105001768/169348692-800597b7-5adf-4445-b319-ecc59ab784fb.png)![image](https://user-images.githubusercontent.com/105001768/170541352-8bf1ca41-9b8d-4d2a-bb36-6b0aaae5d71f.png)Microwave sensor+ Spur mechanism|



## Generated concepts
### Design 1
![IMG_E0773](https://user-images.githubusercontent.com/105001768/170626787-45f18279-0953-40c9-b4d4-23429267a752.JPG)
![IMG_E0774](https://user-images.githubusercontent.com/105001768/170626821-5f044ca4-4664-4d91-bb92-f2095996a433.JPG)



### Design 2

![IMG_E0776](https://user-images.githubusercontent.com/105001768/170627044-d66b46fb-600d-4208-9408-64a5531a59a8.JPG)



### Design 3
![IMG_E0775](https://user-images.githubusercontent.com/105001768/170627063-18b6421d-92ef-456d-a3d0-f1fe7f92fcbb.JPG)




   

### Design 4

![IMG_20220601_003608257](https://user-images.githubusercontent.com/105306922/171266297-2ace19d6-fa37-4f2c-ac9b-6dd149b9be34.jpg)




![IMG_20220601_001824277](https://user-images.githubusercontent.com/105306922/171264095-c6d8fd45-4e5f-406d-984e-082122b9c70e.jpg)




























