## Grafana
### Contact Points (Line Notify)
**Steps:**
1. Click Alerting => Select Contact points 

![image](https://user-images.githubusercontent.com/77714043/212526861-0e4aee30-ca4d-453b-8eba-a9a077d537d5.png)

2. Click New contact point 

![image](https://user-images.githubusercontent.com/77714043/212526868-90b9d92e-b1e9-47f5-a3f4-c483e4779e94.png)

3. Create Contact point

![image](https://user-images.githubusercontent.com/77714043/212526872-31c4c757-042e-4efe-a3cb-c39aa3a78e74.png)

4. Click Test => Click sent test notification (ถ้าสำเร็จจะมีแจ้งเตือนที่ไลน์)

![image](https://user-images.githubusercontent.com/77714043/212526874-5384636c-8f3e-45b8-8523-67905a5e56dc.png)

![image](https://user-images.githubusercontent.com/77714043/212526879-3e0ae6cc-fbe7-4510-a710-6ea12eee54f3.png)

![image](https://user-images.githubusercontent.com/77714043/212526882-d3c82d1f-6d96-475f-b9a1-c0722fd46760.png)

5. Click save contact point

![image](https://user-images.githubusercontent.com/77714043/212526886-9295bdad-9e3c-42fa-80c6-b7871dcaaccf.png)


### Notification policies
**Steps:**
1. Click Alerting => Select Notification policies

![image](https://user-images.githubusercontent.com/77714043/212526893-6b25290e-4d86-461c-a35b-3f82af32b3e1.png)

2. Click New policy

![image](https://user-images.githubusercontent.com/77714043/212526895-905398a3-ddd1-46f9-9a57-ffc8f22ae32b.png)

3. Matching labels => Contact point => Click save policy <br>

![image](https://user-images.githubusercontent.com/77714043/212526899-fef122af-0e33-47a4-a3dd-50ffb7192a8e.png)

### Alert rules
**Steps:** <br>
1. Click Alerting => Select Alert rules 

![image](https://user-images.githubusercontent.com/77714043/212526907-2bbb34be-43a5-4177-afb5-67d6322e78a3.png)

2. Click New alert rule 

![image](https://user-images.githubusercontent.com/77714043/212526913-e9aabe66-6f51-4b0a-b08a-4cfae6017a5a.png)

3. Set a query and alert condition => Click Run queries 

![image](https://user-images.githubusercontent.com/77714043/212526924-7b88339f-6ce4-4348-9530-3fcd554f9ce9.png)

![image](https://user-images.githubusercontent.com/77714043/212526934-6b7a1b72-6d47-4f7f-8fd4-946a3739e7ac.png)

4. Set alert condition (เลือก Condition ที่เราต้องการ จากตัวอย่างนี้เลือก C - expression) <br>

![image](https://user-images.githubusercontent.com/77714043/212526939-200d18a0-24e9-422d-8977-c90c1fb99938.png)

5. Set Alert evaluation behavior 

![image](https://user-images.githubusercontent.com/77714043/212526942-fd17791a-da6d-4b2a-9255-16e681b2ce4a.png)

6. Add details for your alert (ในกรณีนี้เราสามารถเลือกสร้าง Folder เองได้เลย) 

![image](https://user-images.githubusercontent.com/77714043/212526947-9f49a102-8d2c-465e-a1eb-ea87afd7f54a.png)

7. Notifications 

![image](https://user-images.githubusercontent.com/77714043/212526952-782a8408-a00b-492b-a492-dfbbeaf1350f.png)

8. Click Save & Exit ที่มุมขวาบน 

![image](https://user-images.githubusercontent.com/77714043/212526961-cef50d4d-b9ba-4fec-aa5d-d004439ce132.png)

## Reference 
- https://www.youtube.com/watch?v=qA6RSB4Uxto&ab_channel=Grafana (Grafana Alert)
- https://jainsaket-1994.medium.com/line-chat-token-for-line-notify-api-for-group-7f9fe72a182e (Grafana: Line Notify)