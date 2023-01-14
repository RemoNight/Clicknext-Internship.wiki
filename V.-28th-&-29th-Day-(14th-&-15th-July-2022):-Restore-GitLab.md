# Restore gitlab
- นำ file data มา restore ลงบนเครื่องเพื่อให้ตัวเครื่องมีข้อมูลคล้ายเครื่องจริงที่จะทำการ update

## Install Unzip & Rclone
- ต้องลงตัว unzip (หรือจะมีตัวอื่น ๆ ที่มันแนะนำมา เช่น 7z, busybox ) ก่อนจึงจะสามารถ install rclone ได้ 

![image](https://user-images.githubusercontent.com/77714043/212491406-1e1ef4fa-60b4-42c5-9b72-97cdd8bbcce5.png)


**Steps:** <br>

1. Install library: unzip
```
$ yum install unzip
```
2. ใช้ clone data file จาก ais cloud <br>
```
$ curl https://rclone.org/install.sh | sudo bash
```

## Install Screen
1. 
```
$ yum install screen
```

## Rclone Config
**Steps:** <br>

1. Create rclone config 
```
$ rclone config
```

![image](https://user-images.githubusercontent.com/77714043/212491418-99fc5083-beb5-49d8-9cd8-da04cb3786d3.png)

2. เพิ่มรายละเอียดต่าง ๆ ลงในไฟล์ rclone.conf
```
$ vi .config/rclone/rclone.conf
```

![image](https://user-images.githubusercontent.com/77714043/212491423-fd27e489-8f6b-47c4-93ed-431cbfb431fb.png)

3. ทำการให้ permission กับไฟล์ rclone.conf 
```
$ chmod 600 .config/rclone/rclone.conf
``` 

## Download file data from AIS Cloud (Screen)

**Steps:** <br>

1. Create screen (Name Screen: test)
```
$ screen -S test 
```
2. ทำการเข้าไปใน screen
```
$ screen -r 
```
3. เพิ่มคำสั่งนี้ลงใน screen เพื่อทำการโหลด file data 
```
$ rclone sync backup_ais_cloud:project/hubdev/data/1657739690_2022_07_14_13.12.15_gitlab_backup.tar .
```
4. Completed (รอจนกว่าจะโหลด file data เสร็จ)

## Restore file data on GitLab
**Steps:** <br>

1. Copy file & give permission
```
$ cp 1657739690_2022_07_14_13.12.15_gitlab_backup.tar /var/opt/gitlab/backups/
$ chown git:git /var/opt/gitlab/backups/1657739690_2022_07_14_13.12.15_gitlab_backup.tar
```

2. Stop service: puma, sidekiq & check status
```
$ gitlab-ctl stop puma
$ gitlab-ctl stop sidekiq
$ gitlab-ctl status
```

3. Restore file data
```
$ gitlab-backup restore BACKUP=1657739690_2022_07_14_13.12.15
```

4. Reconfigure, restart and check GitLab
```
$ gitlab-ctl reconfigure
$ gitlab-ctl restart
$ gitlab-rake gitlab:check SANITIZE=true
```

5. Completed

## Download file git-config from AIS Cloud (Screen)
- ถ้าไม่ได้โหลดไฟล์ gitlab-config จะไม่สามารถเปิดหน้าเว็บ https://hubdev.clicknext.co.th/ (ด้วย ip: 27.254.99.190 ได้ เพราะปกติจะเป็น ip: ) <br>
**Steps:**
1. Create Screen (screen name: test)
```
$ screen -S test
```
2. เพิ่มคำสั่งนี้ลงใน screen เพื่อทำการโหลด file gitlab-config
```
$ rclone sync backup_ais_cloud:project/hubdev/git-config/etc-gitlab-1657998899_2022_07_17.tgz .
```
3. หลังจากโหลด file gitlab-config ให้ทำการแตกไฟล์ที่โหลดมา (จำไม่ได้ว่าอยู่ path ไหน)
```
$ tar xvfz etc-gitlab-1657826095_2022_07_15.tgz
```
4. ต้องนำทุกไฟล์ที่แตกมาเข้าไปไว้ใน /etc/gitlab (เพราะไม่รู้ว่าตอนแรกอยู่ path ไหนเลยต้อง cp ไปแบบนี้)
```
$ cp -r /root/etc/gitlab/* .
```
5. ทำการ reconfig gitlab
```
$ gitlab-ctl reconfigure
```

// ยังไม่จบต้องมาเขียนต่อ!!!

// อย่าลืมเอารูปมาแปะหลังเสร็จแล้ว

# Reference
- https://rclone.org/install/ (Install rclone)
- https://docs.gitlab.com/ee/raketasks/backup_restore.html (Backup & Restore)
- https://docs.gitlab.com/ee/raketasks/restore_gitlab.html (Restore GitLab)
- https://docs.gitlab.com/ee/raketasks/backup_gitlab.html (Backup GitLab)