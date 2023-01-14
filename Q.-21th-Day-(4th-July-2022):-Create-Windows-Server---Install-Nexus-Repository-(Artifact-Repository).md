**Assign:**
- สร้างภายใต้เครื่อง Windows-Hyper V 
    - 192.168.60.1
    - user : Administrator
    - pass : ClickNext@UAT
    - RAM 8 GB
    - CPU 4 Core
    - HDD 200 GB
- windows server std 2019 / 2022
    - IP : 192.168.60.136 
    - GATEWAY : 192.168.60.254
    - USER : Administrator
    - PASS : ClickNext@123 <br>

**Steps:**
1. Download Microsoft Remote Desktop เพื่อ remote จาก Mac ไป Windows


# Install Nexus Repository (Artifact Repository)
- ไม่ต้องทำการติดตั้ง java jdk เพราะเราเคยติดตั้งนเครื่อง mook@10.0.1.117 อยู่แล้วว <br>

**Steps:**
1. Remote to mook@10.0.1.117
```
$ ssh mook@10.0.1.117
```
2. Update the system package
```
$ sudo apt update
```
3. Move to /opt directory
```
$ cd /opt
```
4. Download the SonaType Nexus
```
$ sudo wget https://download.sonatype.com/nexus/3/latest-unix.tar.gz
```
5. Extract the Nexus repository
```
$ tar -zxvf latest-unix.tar.gz
```
6. Rename the extracted Nexus (version: 3.40.1-01)
```
$ mv /opt/nexus-3.40.1-01 /opt/nexus
```
7. Create new user named nexus to run nexus service
```
$ sudo adduser nexus
```
8. Set no password for nexus
```
$ sudo visudo
```

![image](https://user-images.githubusercontent.com/77714043/212460950-149f0c42-960f-4c1b-9972-293da0d9ffb0.png)

9. ให้ Permission กับ file & directory ต่าง ๆ เกี่ยวกับ Nexus เพื่อ Nexus user
```
$ chown -R nexus:nexus /opt/nexus
$ chown -R nexus:nexus /opt/sonatype-work
```
10. Add info detail in /etc/systemd/system/nexus.service
```
$ nano /etc/systemd/system/nexus.service
```

![image](https://user-images.githubusercontent.com/77714043/212460957-d7c77753-077c-447d-875c-6b6d6796852f.png)

11. Start nexus service
```
$ systemctl start nexus
```
12. Enable nexus service
```
$ systemctl enable nexus
```
13. Check status nexus service
```
$ systemctl status nexus
```

![image](https://user-images.githubusercontent.com/77714043/212460963-f3eacb49-8300-4987-8487-27d81c2902a1.png)




## Change port nexus
- ตอนแรก default port ของ nexus เป็น 8081 ซึ่งมันจะชนกับ jenkins เราเลยจะทำการเปลี่ยน port จาก 8081 -> 9001 บน Config Nexus <br>

**Steps:**
1. แก้ไขเกี่ยวกับ port ภายใน nexus.properties (เป็น config ของ nexus)
```
$ vim /opt/sonatype-work/nexus3/etc/nexus.properties
```

![image](https://user-images.githubusercontent.com/77714043/212460970-3165b1e6-6c41-4c49-b33c-e1bfcb467bc8.png)

2. Restart nexus
```
$ systemctl restart nexus
```
3. Completed

![image](https://user-images.githubusercontent.com/77714043/212460974-a1c24f1a-0038-4496-901a-aa0c9171dbf9.png)


## Reference
- https://www.fosstechnix.com/how-to-install-nexus-repository-on-ubuntu/ (Install Nexus)
- https://stackoverflow.com/questions/42210934/how-to-customize-sonatype-nexus-running-port (Change default port nexus)