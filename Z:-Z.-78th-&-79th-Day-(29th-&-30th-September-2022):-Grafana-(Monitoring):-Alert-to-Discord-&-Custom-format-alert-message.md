## Discord
- สร้าง webhooks เพื่อที่จะเชื่อมต่อ Discord กับ Grafana <br>

**Steps:** <br>
1. Select server => Click Server Settings 

![image](https://user-images.githubusercontent.com/77714043/212527033-653af24c-beec-405d-9da4-d8bd8d3383fd.png)

2. Click Integrations 
 
![image](https://user-images.githubusercontent.com/77714043/212527039-45081d8d-1257-44e9-acfc-b351fd1f46c5.png)

3. Click Webhooks 

![image](https://user-images.githubusercontent.com/77714043/212527049-ced9015b-2f4c-4e90-9988-f7b530320e0c.png)

4. Create Webhooks => Click New Webhook => Input name => Select channel => Click Copy Webhook URL 

![image](https://user-images.githubusercontent.com/77714043/212527055-3c4778cc-c4ef-4fcc-bba3-c01a530219cc.png)

## Grafana
### Alert rules

**Steps:** <br>
1. Click Alerting => Click Alert rules => Click Edit 

![image](https://user-images.githubusercontent.com/77714043/212527061-fa345096-9ca6-4023-ac4b-cd741279624a.png)

2. Input Summary & Annotations 

![image](https://user-images.githubusercontent.com/77714043/212527067-334807fc-c143-413a-83b4-50184e71218d.png)

3. Click Save & Exit 

![image](https://user-images.githubusercontent.com/77714043/212527069-3bc7dbc0-1d99-491a-804a-fd27ca1d6ea5.png)

### Contact points (Create template)
**Steps:** <br>
1. Click Alerting => Click Contact points => Click New template 

![image](https://user-images.githubusercontent.com/77714043/212527079-5f72b634-4812-410f-ad36-c8649d09271a.png)

2. Input Template name & Content => Click save template (my alert) 

![image](https://user-images.githubusercontent.com/77714043/212527086-52c2fbcd-ac76-4adc-b3e0-ea1ebb819f0b.png)

3. Click New template => Input Template name & Content => Click save template (my message) 

![image](https://user-images.githubusercontent.com/77714043/212527091-4b290d9e-4140-4d41-ac09-e6d4b0de6c97.png)


### Contact points

**Steps:** <br>
1. เข้า Browser: 192.168.60.108:3000 <br>
2. Click Alerting => Click Contact points => Click Edit ที่ Notifications (ที่เราได้สร้าง Line Notify ไว้ในตอนแรก) 

![image](https://user-images.githubusercontent.com/77714043/212527095-b33e8e65-337a-481d-9916-70bcb4b82b28.png)

3. Click new contact point type <br>

![image](https://user-images.githubusercontent.com/77714043/212527099-3cdf32d1-b51b-4e2b-9228-7e61374c324c.png)

4. Select Discord => Paste Webhook URL from discord => Input template (Message Content) => Input profile bot (Avatar URL) => Click Test 

![image](https://user-images.githubusercontent.com/77714043/212527102-cb7e5342-2dbc-4aa0-8d15-2d136717c201.png)

5. Click send test notification => Save contact point (Completed.) 

![image](https://user-images.githubusercontent.com/77714043/212527111-ff2d09e3-9885-4e87-a847-c87ef86765a2.png)

![image](https://user-images.githubusercontent.com/77714043/212527114-4d903ff7-3ee0-4514-9c68-f2fbe6da54f0.png)

## Alert Discord
- Completed <br>

![image](https://user-images.githubusercontent.com/77714043/212527117-2e18054b-95d4-42f3-8496-b21e6963e65a.png)


## Note:
- ในไลน์ไม่สามารถจัด format ได้
- จากตอนแรกในไลน์ format เป็นแบบรูปนี้ 

![image](https://user-images.githubusercontent.com/77714043/212527125-2590ad1c-584b-44c2-b20c-a3bb5317c764.png)

เราเลยรู้ว่าตัวแปรมันมีอะไรบ้าง เลยมาทำการดึงข้อมูลและจัด format เองโดยเอาเฉพาะข้อมูลที่เราต้องการจะแสดงเท่านั้น เช่น instance, job, value (อยู่ในขั้นตอน Alert rules ส่วนของ Summary & Annotations) รายละเอียดเพิ่มเติมสามารถดูเพิ่มได้จาก Ref

- {{ with $values.B.Value}} คือ เอา Value ที่มี var = 'B' 

![image](https://user-images.githubusercontent.com/77714043/212527128-214cbba0-c8cf-4325-97b5-a6d2550005fc.png)

- {{ $values.B.Value | humanizePercentage}} คือ ค่า value ใน Value โดยจากตอนแรกเป็น 0.21 แต่พอใช้ function: humanizePercentage เลยกลายเป็น % แทน (21%) <br>

![image](https://user-images.githubusercontent.com/77714043/212527134-773aa765-4138-4258-b942-246e857e1609.png)

## Reference 
- https://community.grafana.com/t/how-to-use-alert-message-templates-in-grafana/67537/3 (Custom alert message)
- https://grafana.com/docs/grafana/latest/alerting/fundamentals/annotation-label/variables-label-annotation/ (Grafana: How to template annotations and labels)
- https://grafana.com/docs/grafana/latest/alerting/fundamentals/annotation-label/template-functions/ (Grafana: Template function)