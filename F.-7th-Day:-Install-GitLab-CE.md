## Install Gitlab on Ubuntu 20.04
**Steps:**
1. Update system & install dependencies
```
$ sudo apt update
$ sudo apt upgrade -y
$ sudo apt install -y ca-certificates curl openssh-server tzdata
```
2. Add the GitLab CE Repository <br>
2.1) Install dependency packages required
```
$ sudo apt update
$ sudo apt install curl debian-archive-keyring lsb-release ca-certificates apt-transport-https software-properties-common -y
```
2.2) Import GitLab repo GPG key
```
$ gpg_key_url="https://packages.gitlab.com/gitlab/gitlab-ce/gpgkey"
$ curl -fsSL $gpg_key_url| sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/gitlab.gpg
```
2.3) Add repository contents
```
$ sudo tee /etc/apt/sources.list.d/gitlab_gitlab-ce.list<<EOF
$ deb https://packages.gitlab.com/gitlab/gitlab-ce/ubuntu/ focal main
$ deb-src https://packages.gitlab.com/gitlab/gitlab-ce/ubuntu/ focal main
$ EOF
```
2.4) Confirm configured repository & install package gitlab => run script (bash เป็นฟีล run script online ที่ไม่ต้องโหลดไฟล์ลงเครื่อง
```
$ sudo apt update
$ curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
```

3. Install GitLab CE on Ubuntu 20.04
```
$ sudo apt update
$ sudo apt install gitlab-ce
```

4. Completed


## Note:
- ต้องเป็น GitLab CE (Community Edition เป็นแบบฟรี) ไม่ใช่ GitLab EE (Enterprise Edition เป็นแบบเสียตัง)