## Terraform
- **อ่าน Document ศึกษาหาข้อมูลเพื่อทำความเข้าใจเกี่ยวกับการทำงานของ Terraform และทำการ install ลงเครื่อง** <br>

Steps:
1. ติดตั้ง Homebrew packages ก่อนแล้วค่อยทำการติดตั้ง Terraform ลงบนเครื่อง FennecFoxy@MacBook-Pro (มีวิธีเลือกติดตั้งหลายแบบ (กรณีนี้เลือกติดตั้งด้วยวิธี MacOS))
```
$ brew tap hashicorp/tap
$ brew install hashicorp/tap/terraform
```
2. ทำการ update ให้ Terraform เป็น version ล่าสุด โดยเริ่มจาก update  Homebrew ก่อน
```
$ brew update
```
3. ทำการ upgrade Terraform ให้เป็น version ล่าสุด
```
$ brew upgrade hashicorp/tap/terraform
```
4. ตรวจเช็คว่าสามารถติดตั้ง Terraform ได้แล้วด้วยคำสั่งนี้ ถ้าติดตั้งได้สำเร็จ จะได้ผลลัพธ์ดังภาพ
```
$ terraform --version
```

![image](https://user-images.githubusercontent.com/77714043/212460212-4f357156-6a8b-45a9-b166-d49dea8b5b0b.png)

5. Completed