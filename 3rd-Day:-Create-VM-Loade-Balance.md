## Load Balance (Nginx)
**Install Nginx Server on mook@10.0.1.112**
1. ssh mook@10.0.1.112 ทำการ ssh เข้าเครื่องนี้เพราะเรากำหนดให้เป็นตัว Load Balance
2. apt-get install nginx -y
3. systemctl --now enable nginx
4. exit จาก mook@10.0.1.112

**Set up Application 1 on mook@10.0.1.113** <br>
5. ssh mook@10.0.1.113 ทำการ ssh เข้าเครื่องนี้เพราะเป็น Engine 1 <br>
6. systemctl status apache2 เพื่อทำการ Check Apache ก่อนว่ายัง Active อยู่มั้ย ถ้า Active ให้ใช้คำสั่ง sudo service apache2 stop เพื่อทำการ Stop Apache ซะก่อน (ไม่งั้นอาจเกิดกรณี Apache กับ Nginx ทับกัน แล้วระบบจะงง) ถ้าไม่ได้ Active ก็ปล่อยผ่านไป <br>
7. vim /var/www/html/index.html เพื่อทำการแก้ไขไฟล์ index.html ตัวอย่างดังภาพ <br>

![image](https://user-images.githubusercontent.com/77714043/212459593-81ee65fe-040e-4442-8df1-03db6b53dfcc.png)

<br> 8. ทำการ Save และ Exit mook@10.0.1.113

**Set up Application 2 on mook@10.0.1.114** <br>
9. ssh mook@10.0.1.114 ทำการ ssh เข้าเครื่องนี้เพราะเป็น Engine 2 <br>
10. ทำเหมือนกับข้นตอนที่ 6 <br>
11. vim /var/www/html/index.html เพื่อทำการแก้ไขไฟล์ index.html ตัวอย่างดังภาพ <br>

![image](https://user-images.githubusercontent.com/77714043/212459612-d789a590-38c3-428c-818d-77f8383a81cc.png)



**Set up an Nginx Load Balancer on mook@10.0.1.112** <br> 
12. vim /etc/nginx/conf.d/load-balancing.conf เพื่อทำการสร้างไฟล์ load-balancing.conf ตัวอย่างภาพ <br> 

![image](https://user-images.githubusercontent.com/77714043/212459620-6da1f6aa-56a9-4af8-ade1-af457a3976e2.png)

13. nginx -t เพื่อ test และ check syntax (ต้องเป็น root ด้วย) ถ้าถูกต้องจะได้ดังภาพ <br> 

![image](https://user-images.githubusercontent.com/77714043/212459628-f002525c-fa22-475a-8a1e-7f76bc6751fb.png)

14. systemctl restart nginx เพื่อทำการ restart nginx

**Result** <br>
15. พิมพ์ loadbalancing.example.com ลงใน Browser ผลลัพธ์จะได้ <br>

![image](https://user-images.githubusercontent.com/77714043/212459637-ad284dba-737f-4fba-9c86-7f57a124a507.png)

16. กด Reload หน้านี้ ผลลัพธ์จะได้อีกแบบนึงแทนดังภาพ <br>

![image](https://user-images.githubusercontent.com/77714043/212459645-c78360b5-ba3b-43a0-ae20-44007c3453fe.png)




## Forcehosts
- ต้องทำ Set up hosts file ทุกครั้งก่อนที่เราจะเอา Server_name ไปใส่ใน Browser เพราะไม่งั้นเวลาเราเอา Server_name ไปใส่ใน Browser ยังไงก็หาไม่เจอ !! <br>

1. vim /etc/hosts และเพิ่มตัว loadbalancing.example.com ลงไปในไฟล์ hosts ดังภาพ <br>

![image](https://user-images.githubusercontent.com/77714043/212459657-7d7ddbb0-19be-4ae2-9a29-cf6fafbbc25a.png)
