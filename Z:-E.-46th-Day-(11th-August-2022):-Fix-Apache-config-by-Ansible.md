**Assign:**

* ให้แก้ config ภายใน path นี้ /etc/apache2/mods-available/mpm_prefork.conf โดยใช้ ansible
* พี่ทิวอยากให้ทำแบบ playbook (ex. playbook.yml)
* ต้องมีไฟล์ hosts ด้วย เพื่อที่จะได้ระบุ hosts ได้

**Steps:** <br>
- ทำบนเครื่องตัวเอง FennecFoxy@MacBook-Pro <br>
1. ทำการสร้าง Folder แล้วทำการเปิด vscode
```
$ mkdir ansible
$ cd ansible
$ code .
```
2. ทำการสร้างไฟล์ config พร้อมกับ setting ต่าง ๆ ที่เราต้องการจะนำไปแก้ไขในเครื่อง VM ตัวอื่น ๆ (ผ่าน vscode)
 
![image](https://user-images.githubusercontent.com/77714043/212493419-b90f0c57-b68c-48c4-8c8d-2cb7cab54c61.png)

3. ทำการสร้างไฟล์ที่เก็บข้อมูลกลุ่ม hosts ต่าง ๆ ที่เราต้องการจะแก้ไข config (ผ่าน vscode)

![image](https://user-images.githubusercontent.com/77714043/212493427-7d7bdc43-e00e-4a33-a636-837da2166543.png)

4. ทำการโหลด roles โดยต้องเช็คก่อนว่าในเครื่องมี ansible-galaxy มั้ยบน Terminal ใน vscode (ansible-galaxy เป็นเหมือน format ของ roles ที่เราสามารถโหลดมาใช้เพื่อเป็นค่าเริ่มต้นหรือนำมาปรับ setting เองก็ได้)
```
$ ansible-galaxy --version
$ ansible-galaxy init apache-conf
```
5. เขียนไฟล์ Task ตามที่เราต้องการจะสั่งให้ ansible ทำ <br>

- ansible.builtin.copy module – Copy files to remote locations
- ansible.builtin.shell module – Execute shell commands on targets (run คำสั่ง cmd) <br>

![image](https://user-images.githubusercontent.com/77714043/212493432-d4bab6ad-5c47-496c-95b7-51a8e2a5e648.png)

6. ทำการสร้างไฟล์ playbook.yml (จริง ๆ ตั้งชื่อไฟล์ว่าอะไรก็ได้ แต่เราทำเป็นแบบ playbook เลยตั้งชื่อให้เข้าใจง่าย) <br>

![image](https://user-images.githubusercontent.com/77714043/212493439-ba670603-5ccc-4e7a-b8c4-2fa9d19820d6.png)

7. ทำการรัน ansible-playbook บน Terminal บน vscode (-i คือ inventory, -vv คือ options ที่เอาไว้แสดง detail ต่าง ๆ เพิ่มเติม)
```
$ ansible-playbook -i host-mwe.txt playbooks.yml -vv
```

![image](https://user-images.githubusercontent.com/77714043/212493447-7c810692-0ff8-487a-b643-0fb1a84c6cac.png)

8. ใช้คำสั่ง ansible นี้เพื่อเช็คว่าไฟล์ config ได้มีการถูกแก้หรือยัง (ถ้าถูกแก้แล้วจะเจอคำว่า ServerLimit ในไฟล์ conf เพราะว่าในไฟล์ conf เก่าจะไม่มี ServerLimit)
```
$ ansible -i host-mwe.txt all -m shell -a "grep ServerLimit /etc/apache2/mods-available/mpm_prefork.conf"
```

![image](https://user-images.githubusercontent.com/77714043/212493464-2e0a285d-5252-4f45-9c67-0106c154a492.png)

9. Completed
