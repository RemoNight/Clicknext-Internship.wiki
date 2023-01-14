**Assign:**
1. สร้าง Image และ Container Nginx และ Wordpress โดย Docker-compose เพื่อให้ Nginx (Web Server) เตะไปที่  Wordpress (Application) <br>
2. สร้าง Image จาก Dockerfile ที่เป็นตัว Application และให้ทำการสร้าง Nginx (Web server) เพื่อเตะไปยัง Application นั้น (Clone: https://hubdev.clicknext.co.th/mwe-shipping/courier-hub-api & https://hubdev.clicknext.co.th/mwe-shipping/courier-hub-cron)

![image](https://user-images.githubusercontent.com/77714043/212493808-61bcd140-3323-42b4-aaf5-0f9b1daead45.png)

### Dockerfile
EXPOSE => เป็นการกำหนดว่า Port อะไรสามารถเข้าได้บ้าง <br>
Ports => 8080:80 ในกรณีนี้ตัว 8080 เป็น port ที่เราใช้ host (เครื่องเรา) ในการเข้าถึง แต่ในส่วนของ 80 เป็น port ที่อยู่ใน container <br>
VOLUME => ./nginx/conf:/etc/nginx/conf.d ในกรณีนี้ ./nginx/conf เป็นส่วนของต้นทาง (path ใน เครื่องเรา) และหลังเครื่องหมาย : ที่เป็น /etc/nginx/conf.d เป็นส่วนของปลายทาง (path ใน container)


## Note:
- Default ของ Domain หรือพวก Localhost บน Browser จะเป็น port 80 (Ex. mookza.com:80 แต่ 80 จะไม่แสดงเพราะเป็น Default เลยจะแสดงแค่ mookza.com) และ port ส่วนมากที่เปิดบน browser เพื่อลิงค์ไปหา application มักจะเป็น port 80 <br>
- ต้องดูด้วยทุกครั้งว่า Application ของใช้อะไรในการ code เพราะเราจะได้มาดูเกี่ยวกับพวก env ถูกเพราะแต่ละตัวใช้งานต่างกัน ยกตัวอย่างเช่น node ใช้เป็น .env เป็นต้น

Dockerfile 

![image](https://user-images.githubusercontent.com/77714043/212493747-e8897223-76f6-434a-b115-5ce18016eadb.png)

Docker-compose 

![image](https://user-images.githubusercontent.com/77714043/212493753-630eebc5-8094-440d-a043-aa73630be03d.png)

.env file 

![image](https://user-images.githubusercontent.com/77714043/212493759-2f5bc9fb-12da-4242-974c-0cba170cc4aa.png)


### Dockerfile & Docker-compose 
- **ยกตัวอย่าง** เช่น ถ้าเรากำหนดเปิด port 3000 (EXPOSE 3000) เพื่อลิงค์ไปหา port 4001 (ที่กำหนดไว้ใน .env) ใน container เวลาเราจะเข้าถึง application บน browser ก็จะต้องเข้าเป็น mookza.com:3000 จึงจะสามารถเข้าถึง application ได้ **OUTPUT: 200** เพราะถ้าเข้าแบบ mookza.com:80 (หรือ mookza.com) จะไม่สามารถเข้าได้ **OUTPUT: 404** เพราะว่าเราเปิด port ที่อนุญาตให้เข้าได้คือ 3000 ไม่ใช่ 80