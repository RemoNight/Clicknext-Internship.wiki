## Install & Setup Google Cloud
**Steps:**
1. Remote to root@27.254.99.191
```
$ ssh root@27.254.99.191
```
2. Download the Linux 64-bit archive file by this command
```
$ curl -O https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-400.0.0-linux-x86_64.tar.gz
```
3. Extract the contents of the file on root@27.254.99.191
```
$ tar -xf google-cloud-cli-400.0.0-linux-x86.tar.gz
```
4. Add the gcloud CLI to your path
```
$ ./google-cloud-sdk/install.sh
```
5. To initialize the gcloud CLI, run gcloud init
```
$ ./google-cloud-sdk/bin/gcloud init
```
6. To check version of the gcloud CLI, run the command
```
$ gcloud version
```
7. Enable the API from Google Cloud console
```
$ gcloud services enable artifactregistry.googleapis.com
```
8. Docker security group is called docker. To add your username, run this command.
```
$ sudo usermod -a -G docker root
```
9. Completed


## Create Project & Artifact Repository on Google Cloud
**Steps:**
1. Create Project <br>

![image](https://user-images.githubusercontent.com/77714043/212494057-01cb7600-91f1-4ae5-956a-38c3278637cd.png)

![image](https://user-images.githubusercontent.com/77714043/212494067-7c56ec31-a071-4a85-be1c-f36e22ebd165.png)

![image](https://user-images.githubusercontent.com/77714043/212494072-db8d2fac-489d-440a-be0a-81d5a44a8af8.png)

2. Enable Artifact Registry API <br>

![image](https://user-images.githubusercontent.com/77714043/212494074-32007d31-0829-44dc-ace0-382f69ac51e1.png)

3. Create Artifact Repository on your project

![image](https://user-images.githubusercontent.com/77714043/212494080-6f5a6ed7-5516-4dd7-b2d6-dfb187856d68.png)

![image](https://user-images.githubusercontent.com/77714043/212494086-eb7be7ae-1364-4571-adb1-fd54588efc66.png)

4. Completed. <br>

![image](https://user-images.githubusercontent.com/77714043/212494090-35391f95-929c-4088-ab87-2260a580c50a.png)


## Authenticate to Artifact Registry
**Steps:**
1. To configure authentication with user credentials
```
$ gcloud auth login
```

![image](https://user-images.githubusercontent.com/77714043/212494096-a29a22d0-1dac-40a3-bdd3-76685b449dde.png)

2. Copy Link from step 1 & Paste to browser <br>

![image](https://user-images.githubusercontent.com/77714043/212494105-0072b05a-f12b-41fd-a718-63efef1b1b0a.png)

3. Copy validation code from step 2 & paste to terminal (Completed.) <br>

![image](https://user-images.githubusercontent.com/77714043/212494110-25298189-cd58-476c-92ee-35463466b8b4.png)
 
4. Gcloud credential helper
```
$ gcloud auth configure-docker asia-southeast1-docker.pkg.dev
```
5. Using a service account key
```
$ cat key.json | docker login -u _json_key_base64 --password-stdin https://asia-southeast1-docker.pkg.dev
```
6. Completed.


## Build Images (manual)
**Steps:**
1. Remote to root@27.254.99.191
```
$ ssh root@27.254.99.191
```
2. Build images by this command (path application: /root/trr-mgnt/web1/data/front)
```
$ docker build -t mook/node-vuejs:1 /root/trr-mgnt/web1/data/front
```

## Push Image to Google Cloud Artifact
**Steps:**
1. Docker tag (Ref: docker tag SOURCE-IMAGE LOCATION-docker.pkg.dev/PROJECT-ID/REPOSITORY/IMAGE:TAG)
```
$ docker tag mook/node-vuejs:1 asia-southeast1-docker.pkg.dev/fiery-plate-361210/test/mook/node-vuejs
```
2. Push Image to Artifact (Ref: docker push LOCATION-docker.pkg.dev/PROJECT-ID/REPOSITORY/IMAGE:TAG)
```
$ docker push asia-southeast1-docker.pkg.dev/fiery-plate-361210/test/mook/node-vuejs:latest
```

## Reference
- https://cloud.google.com/sdk/docs/install (Install Gcloud)
- https://cloud.google.com/artifact-registry/docs/docker/authentication (Authentication to gcloud)
- https://cloud.google.com/artifact-registry/docs/docker/pushing-and-pulling (Push Images to Artifact)
