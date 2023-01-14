**Install Apache2 on Linux (Proxmox)** 

***Steps:*** https://ubuntu.com/tutorials/install-and-configure-apache#1-overview หลัก ๆ ทำตามขั้นตอนลิงค์นี้
บันทึกเพิ่มเติม: ตั้ง ServerName ว่า gci.example.com ซึ่งมันมี DomainName นี้อยู่ใน Browser จริง ๆ ทำให้ต้องมา Hosts mapping file ก่อน (ref: https://docs.rackspace.com/support/how-to/modify-your-hosts-file/) <br>

![image](https://user-images.githubusercontent.com/77714043/212459498-8dce3621-6490-4fdc-88f4-271165123fc0.png)

**(เปิดด้วย Run as administrator แล้วพิมพ์ตามภาพนี้ ที่สำคัญห้ามลืม Save!!)
ถึงจะสามารถเข้า gci.example.com ที่เราเขียนขึ้นมาได้แบบนี้

![image](https://user-images.githubusercontent.com/77714043/212459506-6572589e-4c6b-46bf-9d42-097e762ad9df.png)



**Change name log file (เป็นการแยก log)**
- จาก /etc/apache2/sites-available ภายในไฟล์ gci.conf ตอนแรกเป็น CustomLog ${APACHE_LOG_DIR}/access.log combined ก็มาทำการเปลี่ยนชื่อไฟล์ในส่วนของ access.log เป็น new.log แทน ซึ่งไฟล์อยู่ใน /var/log/apache2 หลังจากนั้นอย่าลืมใช้คำสั่ง apachectl -t เพื่อ check syntax แล้วก็ systemctl restart apache2 ด้วยทุกครั้ง


**LAMP Stack**
- Install MySQL กับ PHP แล้วทำการ Query ข้อมูลจาก Database (MySQL) โดยที่เรามาสร้าง Database เองแล้วนำมาแสดงบนเว็บดังภาพ <br>

![image](https://user-images.githubusercontent.com/77714043/212459514-c84288b3-d95f-4822-bee2-9583511d19fb.png)


ref: 
- https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-ubuntu-18-04