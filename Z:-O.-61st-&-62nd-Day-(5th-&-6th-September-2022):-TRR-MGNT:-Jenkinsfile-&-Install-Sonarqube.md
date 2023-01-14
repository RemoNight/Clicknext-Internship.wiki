**Assign:**
- create VM on proxmox 27.254.208.54, IP : 27.254.99.192, user : ubuntu, pass : Dota4452@, OS : ubuntu 20.04

- spec requirement for install Sonarqube
- integrate sonarqube in jenkinsfile

## Docker-compose in jenkinsfile (Sed command)
- ใช้คำสั่ง sed command ในการคอยเปลี่ยน tag version เช่น จาก vuejs:49 ก็จะเปลี่ยนเป็น vuejs:50 แทนเมื่อมีการ build image ใหม่

![image](https://user-images.githubusercontent.com/77714043/212494328-e57f6108-9369-4048-84e5-fb257b957264.png)

- โดยการใช้ sed ในครั้งนี้จะทำการเปลี่ยนคำว่า tag_version ใน docker-compose.yaml เป็น build_id (number of version) ที่สร้างขึ้นมาใหม่ทุกครั้ง 
```
stage('Edit docker-compose') {
    steps {
        sshagent(credentials : ['pk-key']) {
             // sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'ls -l' "
             // sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'gcloud auth activate-service-account --key-file=$GOOGLE_SERVICE_ACCOUNT' "
             sh "sed -i s/tag_version/${BUILD_ID}/ docker-compose.yaml"
             sh "scp docker-compose.yaml root@27.254.99.191:/root/trr-mgnt/docker-compose.yaml"
             sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'cd /root/trr-mgnt && docker-compose down ' "
             sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'cd /root/trr-mgnt && docker-compose up -d ' "
        }
    }
}
```



## Install Sonarqube
- อ่าน Document ในส่วนของ Requirements ให้ดี
- ระวังเรื่องของ Permission ในการ run file (ยกตัวอย่างกรณีนี้ ไฟล์ต้อง run ด้วย user: sonar(ที่เราตั้ง) ไม่ใช่ root)
- ทำการ chown ให้กับไฟล์ที่จำเป็นต้อง run read write
- อย่าลืมเช็ค logs เวลามี error หรือ service fail (cmd: tail -f /opt/sonarqube/logs/es.log เป็นต้น) <br>

**Steps:**
1. Download SonarQube from official <br>

![image](https://user-images.githubusercontent.com/77714043/212494345-b3420a8f-5ad0-4c45-a7cc-8c4aa0732b14.png)

2. โยนไฟล์ sonarqube ที่เป็น .zip (path: Desktop) ไปที่เครื่อง root@27.254.99.192
```
cd Desktop/
scp sonarqube-9.6.1.59531.zip root@27.254.99.192:/root
```
3. remote to root@27.254.99.192
```
$ ssh root@27.254.99.192
```
4. Install unzip เพื่อแตกไฟล์ sonarqube.zip
```
$ apt -y install unzip
```
5. แตกไฟล์ zip
```
$ unzip sonarqube-*.zip -d /opt
```
6. เปลี่ยนชื่อ Folder จาก sonarqube-9.6.1.59531 เป็น sonarqube แทน
```
$ mv /opt/sonarqube-* /opt/sonarqube
```
### Create user for Sonarqube
7. Add user
```
$ useradd sonar
```
8. Set password
```
$ passwd sonar
```
9. ให้ permission sonar ในการเข้าถึง directory sonarqube เพื่อที่จะสามารถ run ได้ (ต้องมาเช็คให้ดีว่าทุก directory มี owner:group เป็นของ sonar ทั้งหมดแล้ว (ตอนแรกจะเป็น root แต่เราต้องเปลี่ยนให้เป็น sonar ทั้งหมด)) ดังภาพด้านล่าง
```
$ cd /opt 
$ chown -R sonar:sonar sonarqube/
```

![image](https://user-images.githubusercontent.com/77714043/212494359-d7d16738-5a04-423e-8485-795c80982836.png)

**Note:** <br>
- การ su เพื่อเปลี่ยนจาก user: root ไปเป็น sonar ด้วยคำสั่งนี้
```
$ su - sonar
```

### Install JavaJDK
10. Update & Upgrade
```
$ apt update 
$ apt upgrade
```
11. Download JavaSDK
```
$ apt install openjdk-11-jdk
```
12. Increase the Virtual memory (แบบ Temperary)
```
$ sysctl -w vm.max_map_count=524288
$ sysctl -w fs.file-max=131072
$ ulimit -n 131072
$ ulimit -u 8192
```

### Install PostgreSQL Database
13. Add GPG key
```
$ wget -q https://www.postgresql.org/media/keys/ACCC4CF8.asc -O- | sudo apt-key add -
``` 
14. Add repo
```
$ echo "deb [arch=amd64] http://apt.postgresql.org/pub/repos/apt/ focal-pgdg main" | sudo tee /etc/apt/sources.list.d/postgresql.list
```
15. Update & Upgrade
```
$ apt update
$ apt upgraade
```
16. Install PostgreSQL 13
```
$ apt install postgresql-13
```
17. Check the status of PostgreSQL service
```
$ systemctl status postgresql
```
### Create a database for Sonar
18. Create a PostgreSQL database for Sonarqube ก่อนจะทำการ set password
```
$ passwd postgres
```
19. ทำการเปลี่ยนจาก root เป็น postgres user
```
$ passwd postgres
```
20. Create a  new user เพื่อจะ access the database สำหรับ Sonarqube
```
$ createuser sonarqube
```
21. Switch to the PostgreSQL shell
```
$ psql
```
22. Set a password
```
$ ALTER USER sonarqube WITH ENCRYPTED password 'Dota4452@';
```
23. Create a new database for PostgreSQL
```
$ CREATE DATABASE sonardb OWNER sonarqube;
```
24. ออกจาก PostgreSQL shell
```
$ \q
```
25. Back to root user 
```
$ exit
```

## Setup Sonarqube
**Steps:**
1. Open the configuration file
```
$ vi /opt/sonarqube/conf/sonar.properties
```
2. เพิ่มตัวแปรนี้ลงในไฟล์ sonar.properties (3 บรรทัดล่างต้องเพิ่มเอง แต่ 4 บรรทัดบนถูกคอมเม้น (#) อยู่ ดังนั้นให้เอา # ออก ) <br>
3. 

![image](https://user-images.githubusercontent.com/77714043/212494371-57bfdccc-a2e2-4c35-986f-6c8d9169cafc.png)

```
sonar.web.port=9000
sonar.web.host=0.0.0.0
sonar.path.data=/opt/sonarqube/data
sonar.path.temp=/opt/sonarqube/temp

sonar.jdbc.username=sonarqube (user of postgresql)
sonar.jdbc.password=Dota4452@ (password of postgresql)
sonar.jdbc.url=jdbc:postgresql://localhost/sonardb (ชื่อ / ต้องตรงกับ database เช่น database มีชื่อ sonardb ดังนั้น path เลยเป็น /sonardb ตามรูปด้านบน)
```
3. Create SonarQube Systemd service file
```
$ vi /etc/systemd/system/sonar.service 
```
4. In file sonar.service
```
[Unit]
Description=SonarQube service
After=syslog.target network.target

[Service]
Type=forking
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
LimitNOFILE=131072
LimitNPROC=8192
User=sonar
Group=sonar
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
5. Reload the daemon
```
$ systemctl daemon-reload
```
6. Enable & Start SonarQube Service
```
$ systemctl enable sonar 
$ systemctl start sonar 
```
7. เช็คว่า sonar ทำงานรึยังด้วยคำสั่ง
```
$ systemctl status sonar
```

![image](https://user-images.githubusercontent.com/77714043/212494379-da232590-9989-4665-b2dc-828fd242ad85.png)

8. เช็คว่า port 9000 ขึ้นรึยัง (default port sonarqube: 9000) ด้วยคำสั่ง
```
$ netstat -tulpn 
```
- ถ้าขึ้นแบบนี้แปลว่าสำเร็จ <br>

![image](https://user-images.githubusercontent.com/77714043/212494396-dbdfc1d8-1cd3-46b7-ac22-775df9df7617.png)

9. Completed. <br>

![image](https://user-images.githubusercontent.com/77714043/212494401-1ca0f1a3-bda3-446c-ab64-2edcb34b8225.png)



## Check logs
- เป็นขั้นตอนสำหรับเช็ค logs sonarqube เพื่อเช็คว่า sonarqube มี error อะไรบ้างหรือว่าสามารถใช้งานได้ปกติมั้ย โดยเราจะต้องเปิด 2 หน้าต่าง เพื่อที่หน้าต่าง 1 เปิดสำหรับดู log ด้วยคำสั่ง 
```
$ cd /opt/sonarqube/logs
$ tail -f sonar.log
```
- หน้าต่าง 2 เพื่อคอยใช้คำสั่งในการเช็ค log โดยสามารถเช็คได้ด้วยคำสั่งต่อไปนี้
```
$ systemctl start sonar 
$ systemctl stop sonar
```
Example: systemctl stop sonar 

![image](https://user-images.githubusercontent.com/77714043/212494414-c1c933c5-e5cc-4742-a46c-851651acea5b.png)


Example: systemctl start sonar 

![image](https://user-images.githubusercontent.com/77714043/212494420-1a7553ac-5faa-44e1-a7e9-889b4a3259a6.png)





## Note:
- อย่าลืมให้ permission ของ directory sonarqube แก่ user: sonar ในการเข้าถึง (read/write) ทั้งหมดโดยเราจะต้องสร้าง user: sonar ขึ้นมาก่อน เพราะเวลาจะ run service ก็ควรที่จะเป็น user ของตัวมันเองที่ run ไม่ใช่ใช้ root ในการ run service (ไม่ควรจะเป็น root run service)



## Reference
- https://www.cyberciti.biz/faq/how-to-use-sed-to-find-and-replace-text-in-files-in-linux-unix-shell/ (Sed command)
- https://docs.sonarqube.org/latest/requirements/requirements/ (Sonarqube requirements)
- https://www.how2shout.com/linux/install-sonarqube-on-ubuntu-20-04-18-04-server/ (Install Sonarqube)
- https://stackoverflow.com/questions/42889241/how-to-increase-vm-max-map-count (increase vm.max_map_count แบบ persistent)