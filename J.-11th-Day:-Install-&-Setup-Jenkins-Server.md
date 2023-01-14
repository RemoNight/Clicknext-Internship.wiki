# Jenkins
- ทำการ Install Jenkins ลงบน VM (mook@10.0.1.117) และทำการ Setup ต่าง ๆ ภายใน Jenkins Server <br>

**Assign**
- ทำ URL (Domain: mook-jenkins.clicknext.com)
- ทำ SSL (เปลี่ยนจาก http -> https) ใช้ Cert ของ Acme 
## Install Jenkins
**Steps:**
1. Update system
```
$ sudo apt update
```
2. Install OpenJDK 8 (JAVA) & Check Version (เพื่อเป็นการเช็คว่าสามารถติดตั้ง JDK8 แล้วเรียบร้อย)
```
$ sudo apt install openjdk-8-jre
$ java --version (or java -version)
```
3. Import the Jenkins GPG key from Jenkins repository (wget = download)
```
$ wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
```
4. Add the Jenkins package 
```
$ sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
```
5. Update the system's package list
```
$ sudo apt update
```
6. Install Jenkins
```
$ sudo apt install jenkins
```

## Problem & Solve
**Problem:** <br>
- ไม่สามารถ Install Jenkins ได้ในตอนแรก เพราะว่า Port Default ของ Jenkins คือ 8080 ซึ่งมันซ้ำกับ Port Puma ที่กำลังใช้ 8080 อยู่ <br>
**Solve:** <br>
- ทำการเปลี่ยน Default Port ของ Jenkins จาก 8080 เป็น 8081 แทน โดยที่เราจะทำการแก้ port jenkins จากทั้ง 2 path ได้แก่ 1.) /etc/default/jenkins 2.) /lib/systemd/system/jenkins.service

**Steps:** <br>
1. Check port ภายใน VM ว่ามี Service ตัวไหนใช้ Port 8080 ด้วยคำสั่ง (ต้องเป็น root ถึงจะเห็น Detail ทั้งหมด)
```
$ netstat -tulpn | grep 8080
```

![image](https://user-images.githubusercontent.com/77714043/212460365-35ff70e9-3354-4157-bdca-cbe55a3b3ced.png)

จากภาพจะเห็นได้ว่ามี Port Puma (GitLab) กำลังใช้ Port 8080 อยู่
2. ทำการเปลี่ยน Port ภายใน Jenkins ทั้ง 2 path <br>
2.1) Edit Default Port: 8080 -> 8081 (path: /etc/default/jenkins)
```
$ vim /etc/default/jenkins
```

![image](https://user-images.githubusercontent.com/77714043/212460369-6bbddeab-6b14-48de-b5ea-89ab7fd1373f.png)

2.2) Edit Default Port: 8080 -> 8081 (path: /lib/systemd/system/jenkins.service)
```
$ vim /lib/systemd/system/jenkins.service
```

![image](https://user-images.githubusercontent.com/77714043/212460375-e6fb2bc2-6ac1-447b-a6ad-6c6e24c5e6f7.png)

3. Start Jenkins
```
$ systemctl start jenkins
```
4. Check status jenkins (Active = Completed)
```
$ systemctl status jenkins 
```

![image](https://user-images.githubusercontent.com/77714043/212460376-13357226-bd13-4cc4-bff4-5a3c87e4b78e.png)

5. Enable firewall
```
$ sudo ufw enable
```
6. Allow port 8081 on ufw firewall
```
$ ufw allow 8081/tcp
```
7. เนื่องจากเรามีการ allow port 8081 ซึ่งมีการเปลี่ยนแปลงทำให้เราต้อง Reload firewall ด้วยคำสั่ง
```
$ sudo ufw reload
```
8. Check port 8081 ว่ามันเปิดบน firewall ได้แล้ว
```
$ sudo ufw status
```

![image](https://user-images.githubusercontent.com/77714043/212460388-53f9b2af-3b16-43c9-a36b-235caac4aea2.png)

9. เข้า Browser เปิดไปที่ http://10.0.1.117:8081

![image](https://user-images.githubusercontent.com/77714043/212460395-93c7f36a-ce95-42fb-a03c-77c98e4a50ae.png)



## Note:
- หลังจากที่ Enable firewall หรือ Allow port อื่น ๆ แล้ว อย่าลืม Allow Port 22/tcp ด้วย (กรณีที่ถ้ามาเช็คในเครื่อง VM นั้น (ufw status) แล้วไม่พบ Port 22/tcp) ไม่งั้นเราจะไม่สามารถ ssh เข้าเครื่อง VM นั้นได้ (จดเตือนตัวเอง!!)

## Reference
- https://www.linuxtechi.com/install-configure-jenkins-ubuntu-20-04/
- https://linuxhint.com/install-jenkins-on-ubuntu/
- https://medium.com/@ichdamola/fix-e-sub-process-usr-bin-dpkg-returned-an-error-code-1-while-installing-jenkins-7d317f771d0e
- https://stackoverflow.com/questions/28340877/how-to-change-port-number-for-jenkins-installation-in-ubuntu-12-04
- https://askubuntu.com/questions/335457/how-to-uninstall-openjdk
- https://stackoverflow.com/questions/19457867/problems-installing-latest-version-of-jenkins
- https://www.jenkins.io/doc/book/installing/initial-settings/