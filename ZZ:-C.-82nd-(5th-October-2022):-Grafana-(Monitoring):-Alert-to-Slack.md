## Slack
**Steps:**
1. Open browser: https://api.slack.com/apps => Click Create New App 

![image](https://user-images.githubusercontent.com/77714043/212528024-65727d76-a99f-46ea-add4-17b4e377b644.png)

2. Click From scratch 

![image](https://user-images.githubusercontent.com/77714043/212528025-33f92ec5-e893-485a-ac30-9c970a99eb8e.png)

3. Input App Name => Select workspace 

![image](https://user-images.githubusercontent.com/77714043/212528033-99f721fd-5396-47ab-af1f-a27f1c5d6dbe.png)

4. Click Add features and functionality => Click Incoming Webhooks 

![image](https://user-images.githubusercontent.com/77714043/212528046-c308b437-8667-45b3-b051-9aa1ba978ec3.png)

5. Click switch off -> on

![image](https://user-images.githubusercontent.com/77714043/212528048-44bed18a-67bf-4771-9e4a-b197997229e2.png)

![image](https://user-images.githubusercontent.com/77714043/212528053-2b806593-67e3-4c48-a519-bb62eed7137a.png)

6. Click Add New Webhook to Workspace 

![image](https://user-images.githubusercontent.com/77714043/212528060-13de0e4d-78bd-4a52-9b26-a804d0029e2d.png)

7. Select channel => Click Allow 

![image](https://user-images.githubusercontent.com/77714043/212528069-70a0c200-0a7b-4aa1-a121-cdb5e5863c1a.png)

8. Click copy to paste in part slack (Webhook URL) of grafana (Completed.) <br>

![image](https://user-images.githubusercontent.com/77714043/212528073-0780cd03-e910-4131-94ee-5ca7397935c0.png)

## Grafana
- ทำ Alert ไปที่ Channel ของ Slack <br>

**Steps:** <br> 
1. Open browser 192.168.60.108:3000 => Click Alerting => Click Contact Points 

![image](https://user-images.githubusercontent.com/77714043/212528079-50846457-7b52-4025-8aad-a7b95058b440.png)

2. Select Notifications => Click Edit contact points <br>

![image](https://user-images.githubusercontent.com/77714043/212528084-597d6b89-8d73-41ea-8025-9e687d7f5660.png)

3. Click New contact point type => Select Slack => Input Recipient => Input Webhook URL (From App of Slack) <br>

![image](https://user-images.githubusercontent.com/77714043/212528090-591e322e-5f4d-4a81-8743-f247d4e3c42f.png)

4. Click Test => Click Send test notification <br>

![image](https://user-images.githubusercontent.com/77714043/212528096-64c6e1b5-6faa-4a99-9282-93988ebe32df.png)

5. Alert to slack (Successfully) 

![image](https://user-images.githubusercontent.com/77714043/212528103-26325ad5-943e-4690-839b-620c84097779.png)

6. Click Save contact point (Completed.) 

![image](https://user-images.githubusercontent.com/77714043/212528106-4650fda5-be69-4a23-9cc4-558c614684f5.png)




## Reference
- https://medium.com/@_oleksii_/grafana-alerting-and-slack-notifications-3affe9d5f688 (Grafana Alerting and Slack Notifications)