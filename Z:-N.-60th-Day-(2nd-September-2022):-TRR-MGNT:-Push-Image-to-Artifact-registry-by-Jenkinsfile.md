## Create Service account & Key.json
**Steps:**
1. Create Service Account (Ref: gcloud iam service-accounts create NAME [--description=DESCRIPTION] [--display-name=DISPLAY_NAME] [GCLOUD_WIDE_FLAG …])
```
$ gcloud iam service-accounts create mook-account --display-name="TRR-MGNT"
```
2. Check Service Account
```
$ gcloud iam service-accounts list
```
3. Create key.json (location file: root)
```
$ gcloud iam service-accounts keys create key.json --iam-account=mook-account@trr-mgnt.iam.gserviceaccount.com
```


## Permission on Google Cloud
**Steps:**
1. Click IAM & Admin -> Select IAM <br>

![image](https://user-images.githubusercontent.com/77714043/212494156-70991f0c-d1bc-41d5-a841-c701d3f8f6eb.png)

2. Click Add <br>

![image](https://user-images.githubusercontent.com/77714043/212494161-d0217cc3-693e-4696-8682-c99a0a8ad3f6.png)

3. Add principals <br>

![image](https://user-images.githubusercontent.com/77714043/212494168-0091d2d6-3d93-4e52-a77a-d289796db687.png)

4. Completed. <br>

![image](https://user-images.githubusercontent.com/77714043/212494175-ce51e9b6-71c0-417f-90d9-635f998d43da.png)


## Jenkins Credentials for key.json
**Steps:**
1. Click Manage Jenkins -> Select Manage Credentials <br>

![image](https://user-images.githubusercontent.com/77714043/212494179-23583872-5c2e-4b57-8218-983aa8a26c08.png)

![image](https://user-images.githubusercontent.com/77714043/212494182-5a2d880b-c2d6-48b7-a8e7-83a54b535c55.png)

2. Click Jenkins <br>

![image](https://user-images.githubusercontent.com/77714043/212494187-be68da01-f88d-4604-99ca-8ec0167213b8.png)

3. Click Global credentials (unrestricted) <br>

![image](https://user-images.githubusercontent.com/77714043/212494195-0cf7b773-b01a-48d8-a0c8-611029f6eb24.png)

4. Click Add Credentials <br>
!
![image](https://user-images.githubusercontent.com/77714043/212494201-4278a1b3-ddf0-4663-a50f-dc1902b8acf7.png)

5. Select type: Secret file -> Upload file key.json (Download file: key.json in Macbook (Method: cat key.json & copy all text on key.json on root@27.254.99.191 and then vi key.json to paste all text in key.json on Macbook)) -> Input ID -> Click Create <br>

![image](https://user-images.githubusercontent.com/77714043/212494210-fa6b368f-fdc3-4939-9404-90f6da28e498.png)

6. Completed.

![image](https://user-images.githubusercontent.com/77714043/212494214-5a143673-fe49-4529-b38f-e80919cb87a6.png)

## Jenkins Credentials for SSH (Private key)
**Steps:**
1. Click Manage Jenkins -> Select Manage Credentials <br>

![image](https://user-images.githubusercontent.com/77714043/212494218-44b0971b-c0ab-468c-9d31-490346013ffe.png)

![image](https://user-images.githubusercontent.com/77714043/212494224-d86b67ba-fe15-4f8c-aa42-5a703a937c6e.png)

2. Click Jenkins <br>

![image](https://user-images.githubusercontent.com/77714043/212494229-99903f1c-9cac-428e-b42f-6942ad0124a3.png)

3. Click Global credentials (unrestricted) <br>

![image](https://user-images.githubusercontent.com/77714043/212494235-61e133d9-4fff-4803-bfb0-ee68286ec6f6.png)

4. Click Add Credentials <br>

![image](https://user-images.githubusercontent.com/77714043/212494240-372107c2-4a6f-4c73-9964-66ce53fdf1f0.png)

5. Select type: SSH Username with private key -> Input ID: pk-key -> Input username: root -> Input private key (Private key of Macbook -> Command: cat ~/.ssh/id_rsa) -> Click Create

![image](https://user-images.githubusercontent.com/77714043/212494244-26a2e7cb-5a98-43b8-9764-12bb5ddd4c64.png)

6. Completed.

![image](https://user-images.githubusercontent.com/77714043/212494253-b960872e-c09e-4a1d-8d4b-42a2f589f777.png)


## Jenkinsfile
**Steps:**
1. Open Vscode for create jenkinsfile
```
$ cd /Users/blackpearl/Desktop/workspaces/trr-mgnt
$ code .
```

2. Jenkinsfile <br>
```
pipeline {

    environment {
        GOOGLE_SERVICE_ACCOUNT = credentials('trr-mgnt-artifact-sa')
        GCLOUD = '${JENKINS_HOME}/admin-bin/google-cloud-sdk/bin/gcloud'
        LOCATION = 'asia-southeast1-docker.pkg.dev'
        PROJECT_ID = 'trr-mgnt'
        REPOSITORY = 'mook'
        IMAGE_NAME = 'mook/node-vuejs'
        VM = '27.254.99.191'
    }

    agent any

    stages {
        stage('Auth Google Cloud') {
            steps {
                sh "${GCLOUD} auth activate-service-account --key-file=$GOOGLE_SERVICE_ACCOUNT"
                sh "${GCLOUD} auth print-access-token | docker login -u oauth2accesstoken --password-stdin https://${LOCATION}"
            }
        }
        stage('Build image') {
            steps {
                // dir('web1/data/front') {
                sh 'ls -la'
                sh "docker build -t ${LOCATION}/${PROJECT_ID}/${REPOSITORY}/${IMAGE_NAME}:${BUILD_ID} ${WORKSPACE}/web1/data/front"
                // sh "printenv"
                // sh "docker tag mook/node-vuejs:1 ${LOCATION}/${PROJECT_ID}/${REPOSITORY}/${IMAGE_NAME}:${BUILD_ID}"
                // }
                sh 'docker images'

            }
        }
        stage('Push image') {
            steps {
                sh "docker push ${LOCATION}/${PROJECT_ID}/${REPOSITORY}/${IMAGE_NAME}:${BUILD_ID}"
                sh "docker rmi ${LOCATION}/${PROJECT_ID}/${REPOSITORY}/${IMAGE_NAME}:${BUILD_ID}"
                sh 'docker images'
            }
        }
        stage('Pull image') {
            steps {
                sshagent(credentials : ['pk-key']) {
                    // sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'ls -l' "
                    // sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'gcloud auth activate-service-account --key-file=$GOOGLE_SERVICE_ACCOUNT' "
                    sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'docker ps' "
                    sh "ssh -o 'StrictHostKeyChecking no' root@${VM} '/root/google-cloud-sdk/bin/gcloud auth print-access-token | docker login -u oauth2accesstoken --password-stdin https://${LOCATION}' "
                    sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'docker pull ${LOCATION}/${PROJECT_ID}/${REPOSITORY}/${IMAGE_NAME}:${BUILD_ID}'"
                }
            }
        }
    }
}
```
## Reference
- https://cloud.google.com/iam/docs/creating-managing-service-accounts (Service Account)
- https://cloud.google.com/iam/docs/creating-managing-service-account-keys (Service Account Key)
- https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/create (Service Account Key)
- https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/create (Service Account)