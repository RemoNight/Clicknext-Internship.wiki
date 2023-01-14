## Install Grafana
**Steps:**
1. Remote to root@192.168.60.108
```
$ ssh root@192.168.60.108
```
2. Install from APT repository (To install the latest OSS release)
```
$ sudo apt-get install -y apt-transport-https
$ sudo apt-get install -y software-properties-common wget
$ sudo wget -q -O /usr/share/keyrings/grafana.key https://packages.grafana.com/gpg.key
```
3. Add this repository for stable releases:
```
$ echo "deb [signed-by=/usr/share/keyrings/grafana.key] https://packages.grafana.com/oss/deb stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
```
4. After add the repository:
```
$ sudo apt-get update
$ sudo apt-get install grafana
```
5. Start the server with systemd
```
$ systemctl daemon-reload
$ systemctl start grafana-server
$ systemctl status grafana-server
```
6. Configure the Grafana server to start at boot:
```
$ systemctl enable grafana-server.service
```
7. Check port of grafana (Default port of grafana: 3000)
```
$ netstat -tulpn
```

![image](https://user-images.githubusercontent.com/77714043/212494834-8abe7781-a522-4baa-a72a-f6eda037626c.png)

8. Completed. (Default Username: admin & Password: admin)<br>

![image](https://user-images.githubusercontent.com/77714043/212494840-8b0376b5-f7fe-40a1-9d9a-3403850bf793.png)

(Current Password: Dota4452@)

## Reference
- https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/ (Install grafana official)
- https://computingforgeeks.com/how-to-install-grafana-on-ubuntu-linux-2/ (Browser of grafana)
