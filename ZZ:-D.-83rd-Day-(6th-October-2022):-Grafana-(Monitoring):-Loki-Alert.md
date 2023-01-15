## Grafana
**Steps:**
1. Click Alerting => Click New Alert Rule

![image](https://user-images.githubusercontent.com/77714043/212528153-1274cd8b-3a8c-4e21-bb84-7819e76406eb.png)

2. count_over_time({job="audit"} |= `error` [5m])

- count_over_time คือ query ดูเป็นช่วงเวลา
- job="audit" คือ เราจะ query จาก job ที่ชื่อว่า audit (เพื่อดู audit logs ของเครื่อง )
- |= `error` คือ ให้หาคำว่า error จาก logs
- [5m] คือ การกำหนดช่วงเวลา (ในกรณีนี้คือทุก ๆ 5 นาที คือ จาก 5 นาทีก่อนจนถึงปัจจุบันเพื่อค้นหาดูว่ามีคำว่า error มั้ย ในช่วงเวลานั้น)
- Condition คือ จำนวนล่าสุดของ query A มีมากกว่า 0 ตัวมั้ย ถ้าสิ่งที่ query ได้จาก A มีมากกว่า 0 ตัวจะทำการ Alert แต่ถ้าไม่มีจำขึ้น NoData (A คือ query และ B คือ expression ดูได้จากภาพด้านล่าง)

![image](https://user-images.githubusercontent.com/77714043/212528158-81d13fee-e6d1-4a57-9666-1f2937c30745.png)

3. ทำการใส่ชื่อ Rule และเลือก Folder ที่จะเก็บ Alert Rule รวมไปถึงตั้งชื่อ Group ด้วย ดังภาพ => Click Save & Exit

![image](https://user-images.githubusercontent.com/77714043/212528162-2512eb8c-5dfc-465a-bccf-b8a4f7e6e648.png)

4. กรณีไม่มีคำว่า error ใน logs เลยไม่แจ้ง Alert (Completed.) 

![image](https://user-images.githubusercontent.com/77714043/212528168-b83d19d5-bbd6-4a75-9254-86a6392f8a4f.png)

5. กรณีเจอคำว่า success แล้วแจ้ง alert (Completed: ที่ต้องเอาคำว่า success แทนเพราะใน logs ไม่มีคำว่า error หรือ failed เลย จึงลองเป็นคำว่า success ดูเพื่อให้มี alert เด้งแจ้งเตือน) <br>

Alert to Line <br>

![image](https://user-images.githubusercontent.com/77714043/212528174-b3e7990a-e6cf-4858-bea1-130b2f7d7347.png)

Alert to Slack <br>

![image](https://user-images.githubusercontent.com/77714043/212528177-9dcd16d6-0f1c-4eae-9ad0-c77578172e25.png)

## Reference
- https://youtu.be/GdgX46KwKqo (Loki Alert)
- https://github.com/grafana/loki/issues/1422 (การ query ของ loki)