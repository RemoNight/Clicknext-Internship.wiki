## Upgrade paths

![image](https://user-images.githubusercontent.com/77714043/212491595-664e3291-0126-4af7-8202-f7e96903df74.png)



## Move files for upgrade version GitLab from root@27.254.99.190 to root@27.254.62.12
- เนื่องจากว่าเราได้ทำการเตรียมไฟล์ package ต่าง ๆ สำหรับอัพเกรดเวอร์ชั่น gitlab ไว้เรียบร้อยแล้วในเครื่องที่เราได้ทำการซ้อม ทำให้เราสามารถย้าย / นำไฟล์ package พวกนี้ไปไว้ที่เครื่อง product จริงได้เพื่อเป็นการเตรียมความพร้อมในการ upgrade version <br>

**Steps:**
1. Remote to root@27.254.62.12
```
$ ssh root@27.254.62.12 -p 2242
```
2. Move to path /package-gitlab from path /root
```
$ cd package_gitlab/
```
3. Transfer all files from root@27.254.99.190 to root@27.254.62.12 (about: scp & regex)
```
$ scp root@27.254.99.190:/root/gitlab-ce-* .
```

## Steps upgrade version GitLab
1. Remote to root@27.254.62.12 
```
$ ssh root@27.254.62.12 -p 2242
```
2. Backup data
```
$ bash /root/scripts-backup-gitlab/gitlbab-backup.sh
```
3. Create a Screen (เพื่อที่จะได้เป็นการป้องกันให้คำสั่งที่กำลัง run อยู่นั้นยังสามารถทำงานภายใน Screen (background) ได้อยู่ถึงแม้เน็ตจะหลุด เป็นต้น )
```
$ screen -S upgrade-gitlab
```
4. Run rpm for upgrade gitlab on Screen & Reconfig <br>

**GitLab Version 14.0.12**
```
$ rpm -Uvh gitlab-ce-14.0.12-ce.0.el7.x86_64.rpm
$ gitlab-ctl reconfigure
```

**GitLab Version 14.3.6**
- ต้องรอให้ Background Migrations (บน https://hubdev.clicknext.co.th/) ทุกตัวภายใน gitlab version 14.3.6 ติดตั้งเสร็จหมดก่อนจึงจะสามารถ upgrade version อื่นต่อได้
```
$ rpm -Uvh gitlab-ce-14.3.6-ce.0.el7.x86_64.rpm
$ gitlab-ctl reconfigure
$ gitlab-ctl restart postgresql
$ gitlab-ctl restart redis
$ gitlab-ctl reconfigure
```

**GitLab Version 14.9.5**
```
$ rpm -Uvh gitlab-ce-14.9.5-ce.0.el7.x86_64.rpm
$ gitlab-ctl reconfigure
```

**GitLab Version 14.10.5**
```
$ rpm -Uvh gitlab-ce-14.10.5-ce.0.el7.x86_64.rpm
$ gitlab-ctl reconfigure
```

**GitLab Version 15.0.2**
```
$ rpm -Uvh gitlab-ce-15.0.2-ce.0.el7.x86_64.rpm
$ gitlab-ctl reconfigure
$ gitlab-ctl restart
```


**GitLab Version 15.1.0**
```
$ rpm -Uvh gitlab-ce-15.1.0-ce.0.el7.x86_64.rpm
$ gitlab-ctl reconfigure
```

**GitLab Version 15.1.3**
```
$ rpm -Uvh gitlab-ce-15.1.3-ce.0.el7.x86_64.rpm
$ gitlab-ctl reconfigure
$ gitlab-ctl restart
```

## Reference
- https://docs.gitlab.com/ee/update/ (paths version)
- https://packages.gitlab.com/gitlab/gitlab-ce/ (package for upgrade gitlab)
- https://askubuntu.com/questions/327601/how-to-transfer-files-from-one-server-to-another (cmd: scp)