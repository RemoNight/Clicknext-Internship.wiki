**Steps:**
1. Remote to root@27.254.99.190
```
$ ssh root@27.254.99.190
```
2. Download package GitLab <br>

**Package: gitlab version 14.0.12**
```
$ wget --content-disposition https://packages.gitlab.com/gitlab/gitlab-ce/packages/el/7/gitlab-ce-14.0.12-ce.0.el7.x86_64.rpm/download.rpm
```
**Package: gitlab version 14.3.6**
```
$ wget --content-disposition https://packages.gitlab.com/gitlab/gitlab-ce/packages/el/7/gitlab-ce-14.3.6-ce.0.el7.x86_64.rpm/download.rpm 
```
**Package: gitlab version 14.9.5**
```
$ wget --content-disposition https://packages.gitlab.com/gitlab/gitlab-ce/packages/el/7/gitlab-ce-14.9.5-ce.0.el7.x86_64.rpm/download.rpm
```

**Package: gitlab version 14.10.5**
```
$ wget --content-disposition https://packages.gitlab.com/gitlab/gitlab-ce/packages/el/7/gitlab-ce-14.10.5-ce.0.el7.x86_64.rpm/download.rpm
```

**Package: gitlab version 15.0.2**
```
$ wget --content-disposition https://packages.gitlab.com/gitlab/gitlab-ce/packages/el/7/gitlab-ce-15.0.2-ce.0.el7.x86_64.rpm/download.rpm
```

**Package: gitlab version 15.1.0**
```
$ wget --content-disposition https://packages.gitlab.com/gitlab/gitlab-ce/packages/el/7/gitlab-ce-15.1.0-ce.0.el7.x86_64.rpm/download.rpm
```

**Package: gitlab version 15.1.3**
```
$ wget --content-disposition https://packages.gitlab.com/gitlab/gitlab-ce/packages/el/7/gitlab-ce-15.1.3-ce.0.el7.x86_64.rpm/download.rpm
```



3. Run rpm for upgrade gitlab <br>

**GitLab Version 14.0.12**
```
$ rpm -Uvh gitlab-ce-14.0.12-ce.0.el7.x86_64.rpm
$ gitlab-ctl reconfigure
```

**GitLab Version 14.3.6**
- คำเตือน: ไปอ่าน Note ก่อน !!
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

## Note
- ในขั้นตอนการ upgrade gitlab version: 14.0.12 -> version: 14.3.6 เราจะต้องรอจนกว่า Background Migrations

## Reference 
- https://packages.gitlab.com/gitlab/gitlab-ce (package gitlab)
- https://stackoverflow.com/questions/52255035/gitlab-how-to-update-to-latest-minor-version (rpm: upgrade version gitlab)