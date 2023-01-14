**Assign:**
- ให้แก้ config ภายใน  path นี้ /etc/apache2/mods-available/mpm_prefork.conf โดยใช้ ansible
- พี่ทิวอยากให้ทำแบบ playbook (ex. playbook.yml)
- ต้องมีไฟล์ hosts ด้วย เพื่อที่จะได้ระบุ hosts ได้

## Problem & Solve
- กรณีนี้คือมีทั้งตัว python และ pip แล้วแต่เป็น version เก่า <br>

**Problem:**
- ไม่สามารถติดตั้ง Ansible ได้ตอนแรกเพราะว่า pip และ python ไม่ใช่ version ล่าสุด เราต้องอัพเกรดให้เป็น vesion ล่าสุดก่อนด้วย
- มี warning เตือนเกี่ยวกับ python <br>


**Solve:** <br>
- ทำการอัพเกรดให้ pip (latest version: 22.2.2) และ python (latest version: 3.9) เป็น version ล่าสุด <br>
- เพิ่ม PATH ลงในไฟล์ ~/.zshrc <br>

Steps: <br>
1. Upgrade python 3.9 & pip 22.2.2
```
$ brew upgrade python3
$ python -m pip install --upgrade pip
```
2. Verify เพื่อให้แน่ใจว่าทั้ง pip & python เป็น version ล่าสุดแล้ว
```
$ python3 -m pip -V
$ python --version
```
3. ต้องทำการสร้างไฟล์ ~/.zshrc พร้อมกับเพิ่ม PATH เข้าไป (ปล.ถ้ามีไฟล์ ~/.zshrc อบู่แล้วไม่จำเป็นต้องสร้างไฟล์นี้ขึ้นมาแต่ให้ทำการ export PATH แทนได้เลย)
```
$ vi ~/.zshrc
```
เพิ่ม : export PATH="$PATH:/Users/blackpearl/Library/Python/3.9/bin" ในไฟล์ ~/.zshrc <br>

![image](https://user-images.githubusercontent.com/77714043/212493377-c616177a-2305-47a2-8e3d-46b464631e5c.png)

4. Completed

 
## Install Ansible
- ทำบนเครื่องตัวเอง (FennecFoxy@MacBook-Pro)
**Steps:** <br>

1. Installing Ansible
```
$ python3 -m pip install --user ansible
```
2. Upgrading Ansible
```
$ python3 -m pip install --upgrade --user ansible
```
3. Verify ว่าเราสามารถติดตั้งและใช้งาน ansible ได้แล้วจากการ check version
```
$ ansible --version
```
4. Completed <br>

![image](https://user-images.githubusercontent.com/77714043/212493385-ed43bbb2-e858-4773-98bb-c306589d9bc7.png)


## Reference
- https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#pip-install (Install Ansible)
- https://stackoverflow.com/questions/10574684/where-to-place-path-variable-assertions-in-zsh (WARNING: The scripts pip, pip3 and pip3.8 are installed in '/Library/Frameworks/Python.framework/Versions/3.8/bin' which is not on PATH.)
