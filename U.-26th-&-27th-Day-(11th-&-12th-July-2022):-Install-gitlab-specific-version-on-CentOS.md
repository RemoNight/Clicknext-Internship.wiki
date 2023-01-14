**Steps:** <br>
1. Download the repository installer, policycoreutils for SELinux manager, OpenSSH, and postfix
```
$ yum -y install curl policycoreutils openssh-server openssh-clients postfix
```
2. Start the ssh & postfix services
```
$ systemctl start sshd
$ systemctl start postfix
```
3. Enable sshd & postfix service
```
$ systemctl enable sshd
$ systemctl enable postfix
```
4. Add GitLab Repository
```
$ curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash
```
5. Show list GitLab version
```
$ yum --showduplicates list gitlab-ce
```
6. Download GitLab Specific version
```
$ yum install gitlab-ce-13.12.15-ce.0.el7
```
7. Completed.

![image](https://user-images.githubusercontent.com/77714043/212491337-53470384-667d-4b3a-a943-16e67ad0e244.png)
