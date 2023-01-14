## Create VM on Proxmox


## Set up DateTime on Ubuntu
1. ดู list ของ timezone ที่มีใน ubuntu และค้นหา City ที่เราต้องการนั่นคือ Bangkok
```
$ timedatectl list-timezones | grep "Bangkok" 
```
2. เป็นการ Set up DateTime ให้เป็น ทวีป/เมือง ตามที่เราต้องการ
```
$ timedatectl set-timezone Asia/Bangkok 
```
3. Completed

## Hidden text welcome on Ubuntu
1. 
```
$ sudo chmod -x /etc/update-motd.d/*
```
2. Completed

## Set up DateTime History on Ubuntu
1. เป็นการ Set Format ของ Datetime
```
$ HISTTIMEFORMAT="%d/%m/%y %T" 
```
2. เป็นการเพิ่ม export HISTTIMEFORMAT="%d/%m/%y %T" ลงไปในไฟล์ bashrc
```
$ echo 'export HISTTIMEFORMAT="%d/%m/%y %T"' >> ~/.bashrc 
```
3. เป็นการ load HISTTIMEFORMAT จากไฟล์ไปไว้ที่ shell script / cmd prompt
```
$ source ~/.bashrc 
```
4. Completed

## SSH without password
1. เป็นการสร้าง Key
```
$ ssh-keygen 
```
2. **ต้องมาจดเพิ่มเติม** (username@host)
```
ssh-copy-id ubuntu@27.254.99.188 
```
3. Completed

## Sudo su without password
1. ต้องเป็น root ก่อน ถึงจะมี permission
2. เป็นคำสั่งที่ไปแก้ข้อมูลภายใน /etc/sudoers ได้ง่ายขึ้น
```
visudo 
```
3. แก้จาก %sudo ALL=(ALL:ALL) ALL ให้เป็น %sudo ALL=(ALL:ALL) NOPASSWD: ALL เพื่อให้กลุ่ม sudo สามารถเข้าได้เลยโดยไม่ต้องใช้ password <br>

![image](https://user-images.githubusercontent.com/77714043/212459950-6c31272e-3dbd-4faf-8492-1387d0d992dd.png)

4. Ctrl O + Enter + Ctrl X เป็นการ Save file และทำการ Exit
4. Completed

## SSH Root (Permission)
- สามารถเข้าเครื่องได้เฉพาะคนที่มี id_rsa.pub (public key) ในเครื่องเท่านั้น <br>
**Steps:** <br>
1. ไปแก้ไข config
```
$ vi /etc/ssh/sshd_config
```
2. เปิด PubkeyAuthentication เป็น yes และปิด PasswordAuthentication เป็น no <br>

![image](https://user-images.githubusercontent.com/77714043/212459962-cd9b1a53-b1c3-443d-b031-15aa2b80b5c0.png)


