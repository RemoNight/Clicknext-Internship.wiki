**Assign:**
- ทำการโยก Source code  ที่อยู่บน Jenkins ไปไว้ที่เครื่อง Production โดยนำ Source code เหล่านั้นเอาไปไว้ที่ File Share ก่อนแล้วค่อยโยกไปที่ Path Root Document โดยทั้งหมดนี้ทำผ่าน Jenkins file และ GitLab
- ทำที่ branch: test-uat (เป็น branch ที่สร้างขึ้นมาเพื่อทดลองก่อน โดย clone มาจาก branch: uat)
- เราควรทำ jenkins file ผ่าน branch: test-uat ก่อนแล้วค่อยไป merge กับ branch: uat ก่อนที่จะไป merge กับ branch: master
- IP Production: root@52.230.21.169 -p 50000
- IP Dev Machine: root@27.254.99.183 -p 22993

## Jenkins
### Create Credentials
**Steps:**
1. Click Manage Jenkins <br>

![image](https://user-images.githubusercontent.com/77714043/212493526-34adf624-ee1f-4dc4-b83f-1382294a0b07.png)

2. Click Manage Credentials <br>

![image](https://user-images.githubusercontent.com/77714043/212493538-c3c8f015-9fca-4576-9a79-df364c6ff14b.png)

3. Click Global (Stores scoped to Jenkins) <br>

![image](https://user-images.githubusercontent.com/77714043/212493543-03a2ca81-c978-4ff6-b3df-b0b4663574ab.png)

4. Click Add Credentials <br>

![image](https://user-images.githubusercontent.com/77714043/212493552-2c69bc9d-1d47-4105-8cdf-3248b98e11c0.png)

5. Select SSH Username with private key & Fill in detail => Create <br>

![image](https://user-images.githubusercontent.com/77714043/212493555-98671804-c922-4b69-8d18-8686eef132a7.png)

6. Completed

![image](https://user-images.githubusercontent.com/77714043/212493562-ae834c6e-88f0-476b-8653-5a53911acab7.png)


### Jenkins file

![image](https://user-images.githubusercontent.com/77714043/212493574-75bf96a8-ae87-490f-bdf9-d844f64279c1.png)


## Sourcetree
**Steps:**
1. สร้าง Folder (เครื่อง FennecFoxy@ProMac) เพื่อเก็บโฟลเดอร์และไฟล์สำหรับ Clone มาจาก GitLab
```
$ mkdir workspaces
```
2. move to folder: workspaces
```
$ cd workspaces
```
3. Clone repository มาจาก GitLab
```
$ git clone https://hubdev.clicknext.co.th/bms-dev/zoo-e-ticket-cms.git
```
4. Click Add Existing Local Repository <br>

![image](https://user-images.githubusercontent.com/77714043/212493580-8f9f4ae4-602a-4bd3-aa15-dd0d61488b2f.png)


5. ทุกครั้งที่เรา save jenkins file จะมีให้ commit ที่ sourcetree (ที่ branch: test-uat) <br>

![image](https://user-images.githubusercontent.com/77714043/212493586-b42e75f1-5fe6-45e5-b8a2-a1e3b1c6e11c.png)

6. ทำการเขียน comment ว่ารอบนี้เราทำอะไร => กด commit

![image](https://user-images.githubusercontent.com/77714043/212493594-6ff00b8d-6d59-4cee-82a9-f7ac13b71908.png)

7. Click push (branch: test-uat) <br>

![image](https://user-images.githubusercontent.com/77714043/212493597-f54b498e-32d3-4f60-ad2b-b402690bccba.png)

![image](https://user-images.githubusercontent.com/77714043/212493606-93370026-6047-4739-be89-1df7ced10bcd.png)

8. Select Branch uat & click push <br>

![image](https://user-images.githubusercontent.com/77714043/212493614-0931477b-9eba-4334-8494-6d621d625798.png)

9. Completed

## GitLab
**Steps:** <br>
1. หลังจากที่เรา push jenkins เรียบร้อยแล้วให้มาที่ GitLab => Click Merge Requests <br>

![image](https://user-images.githubusercontent.com/77714043/212493624-04e39a8c-edce-4b2b-8380-88984fd0e872.png)

2. Click New Request

![image](https://user-images.githubusercontent.com/77714043/212493628-66036c06-57a9-485f-9d97-b9729749bc1b.png)

3. ให้เลือก branch ที่ต้องการจะ merge เข้ากับ branch: master (กรณีนี้เลือก branch: uat)

![image](https://user-images.githubusercontent.com/77714043/212493633-c93b692d-8c09-4e6b-b192-022100583db3.png)

4. ติ๊กช่อง Delete source branch when merge request is accepted. ออก & Create merge request <br>

![image](https://user-images.githubusercontent.com/77714043/212493636-8706db63-1fa7-4557-8dbc-415c6ced4743.png)

5. ติ๊กช่อง Approve และ Merge (รูปคนละงานกัน แต่ยืมมาเป็นตัวอย่าง) <br>

![image](https://user-images.githubusercontent.com/77714043/212493642-c64f10ec-fc45-4e37-9c45-fe17a7cbaecd.png)

6. มารอดูว่า Deploy สำเร็จมั้ยที่ Jenkins ถ้าสำเร็จจะเป็นสีเขียว ถ้าไม่สำเร็จจะเป็นสีแดง <br>

![image](https://user-images.githubusercontent.com/77714043/212493644-5eadfcb3-420c-4617-a194-1ae3c577ec84.png)



## Reference
- https://ohmyz.sh/#install (install oh my zsh)