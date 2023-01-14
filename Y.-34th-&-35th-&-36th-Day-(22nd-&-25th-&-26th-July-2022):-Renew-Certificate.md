**Assign:**
- เขียน script เพื่อต่ออายุ cert ทุกครั้งที่ cert เหลือนอายุการใช้งานน้อยกว่า 30 วัน (ต่อเองอัตโนมัติ)
## Create Shell Script: renew-cert.sh
**Steps:**
1. Remote to root@27.254.62.100
```
$ ssh root@27.254.62.100
```
2. Create a directory to keep renew-certificate files.
```
$ mkdir renew-cert (location: /root)
```
3. Create a file to renew the certificate file
```
$ vi renew-cert/renew-cert.sh
```

![image](https://user-images.githubusercontent.com/77714043/212491520-fd306b1a-c7ad-4d2f-a8a9-d9127092cb0b.png)

## Create Shell Script: check-expiryday.sh
**Steps:**
1. Create a file to check the expiry day of the certificate file
```
$ vi renew-cert/check-expiryday.sh
```

![image](https://user-images.githubusercontent.com/77714043/212491533-4aca9451-1cae-40a7-95fd-a6a289349d32.png)

## Create Shell Script: line-notify.sh
**Steps:**
1. Create a file to send notifications to line application
```
$ vi renew-cert/line-notify.sh
```

![image](https://user-images.githubusercontent.com/77714043/212491543-aaca71c2-9fd5-4a3f-a8dc-8910acff3aff.png)

## Setting Crontab
- เป็นการ setup เวลาว่าจะให้ run file เวลาไหน (ในครั้งนีเราจะให้มัน run file ทุก ๆ 24 ชั่วโมงเพื่อเป็นการเช็คว่า Cert มีอายุต่ำกว่า 30 วันรึยัง) <br>

**Steps:**
1. setting file crontab
```
$ vi /etc/crontab
```
![image](https://user-images.githubusercontent.com/77714043/212491552-df150138-b835-476c-8b77-228cf86920ad.png)

## Reference
- https://www.cyberciti.biz/faq/find-check-tls-ssl-certificate-expiry-date-from-linux-unix/ (check expiry date cert)
- https://stackoverflow.com/questions/66920940/parsing-the-date-to-calculate-days-until-cert-expiry-from-a-shell-script (check expiry date cert)
- https://stackoverflow.com/questions/21297853/how-to-determine-ssl-cert-expiration-date-from-a-pem-encoded-certificate (check expiry date cert)
- https://crontab.guru/every-12-hours (crontab)