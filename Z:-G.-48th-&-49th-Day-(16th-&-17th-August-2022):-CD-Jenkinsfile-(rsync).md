**Assign:**
- ทำการโยก Source code ที่อยู่บน Jenkins ไปไว้ที่เครื่อง Production โดยนำ Source code เหล่านั้นเอาไปไว้ที่ File Share ก่อนแล้วค่อยโยกไปที่ Path Root Document โดยทั้งหมดนี้ทำผ่าน Jenkins file และ GitLab
- ทำที่ branch: test-uat (เป็น branch ที่สร้างขึ้นมาเพื่อทดลองก่อน โดย clone มาจาก branch: uat)
- เราควรทำ jenkins file ผ่าน branch: test-uat ก่อนแล้วค่อยไป merge กับ branch: uat ก่อนที่จะไป merge กับ branch: master
- IP Production (e-ticket-cms (backend)): root@52.230.21.169 -p 50000
- IP Production (e-ticket (frontend)): root@168.63.232.45 
- IP Dev Machine: root@27.254.99.183 -p 22993
- https://eticket-cms.clicknext.com/
- https://hubdev.clicknext.co.th/bms-dev/zoo-e-ticket-cms
- https://eticket.clicknext.com/
- https://hubdev.clicknext.co.th/dev-hybrid/e-ticket

## Rsync (E-ticket)
- rsync เป็น sync file => จากกรณีนี้เป็นการ sync ไฟล์ทั้งหมดใน folder (ที่เราต้องการ) ที่อยู่ภายในเครื่องของ Jenkins ไปไว้ที่เครื่อง Production
- สามารถมาลองเล่นไฟล์ nop.php เพื่อเช็คได้ว่า Deploy สำเร็จมั้ยโดยผ่าน https://eticket-cms.clicknext.com/nop.php หรือ https://eticket.clicknext.com/nop.php
- อย่าลืม fingerprint ด้วยสำหรับการ ssh ครั้งแรก (ในรูปไม่มีการเขียน StrictHostKeyChecking เพราะว่าพี่นพเคย ssh เข้าเครื่องครั้งแรกให้แล้ว เราสามารถใช้ key ในการ Authen ได้และเราใช้ StrictHostKeyChecking=no ในการแก้ปัญหาที่เราติด เพราะว่า ssh ครั้งแรก ตามภาพ) <br>
- ไปดูเรื่อง '' กับ " " ใน shell cmd ของ jenkinsfile มาด้วย

Jenkinsfile <br>

![image](https://user-images.githubusercontent.com/77714043/212493694-fdc241b4-3034-432a-8d44-528f4ebdc2f2.png)

![image](https://user-images.githubusercontent.com/77714043/212493700-68e4a8ee-b949-4bbd-a9bd-713a96ce7de8.png)


## GitLab Push
- ทุกครั้งที่เรา save jenkinsfile และต้องการ push ขึ้น gitlab สามารถใช้ cmd แบบนี้ก่อนได้แล้วค่อยไปทำการ merge ต่าง ๆ ใน sourcetree หรือ gitlab ก็ได้ (แต่ใน GitLab จะง่ายกว่า)
- branch steps: mook -> demo -> uat <br>
- ทุกครั้งที่ทำแต่ละ step ในการใช้ git ควรจะเช็ค git status

**Steps:**
1. Check status
```
$ git status
```
2. git add
```
$ git add .
```
3. Check status
```
$ git status
```
4. git commit ("comment" คือเป็นการ comment ว่า commit นี้ทำอะไรลงไปเวลาอัพขึ้น GitLab)
```
$ git commit -m "comment" 
```
5. Check status
```
$ git status
```
6. git push
```
$ git push
```

## Refernce
- https://www.atlantic.net/vps-hosting/how-to-use-rsync-copy-sync-files-servers/ (rsync: ssh with port)
- https://www.tecmint.com/sync-files-using-rsync-with-non-standard-ssh-port/ (rsync: ssh with port)