**Assign:**
- ทำการ Connect กันระหว่าง Jenkins & SonarQube
- ทำ Webhook ระหว่าง Jenkins & SonarQube ด้วย
## SonarQube 

**Steps:** <br>
- http://27.254.99.192:9000

1. Click Create Project -> Click Manually 

![image](https://user-images.githubusercontent.com/77714043/212494488-e8d9430f-2df2-40d7-8c18-fc611fdbb0f2.png)

2. Input Name & Key of project 

![image](https://user-images.githubusercontent.com/77714043/212494495-dbff654b-dbff-4a3a-9804-2687add00ce8.png)

### Webhook
3. Click Project Settings -> Select webhook 

![image](https://user-images.githubusercontent.com/77714043/212494503-1d660cd9-3680-4d8c-8192-386b64a2efe8.png)

4. Click create 

![image](https://user-images.githubusercontent.com/77714043/212494510-e3c2254a-98f8-4454-b274-194922dfb90c.png)

5. Input Name & Jenkins URL + /sonarqube-webhook -> Click create 

![image](https://user-images.githubusercontent.com/77714043/212494519-1c8f3b80-a055-4a78-b3ef-5b6ba3c3301e.png)

6. Completed. 

![image](https://user-images.githubusercontent.com/77714043/212494527-d7b83c9e-06c6-4ff3-91f6-dec4fd00173d.png)


## Jenkins Install Plugin: SonarQube
**Steps:** <br>
1. Click Manage Jenkins 

![image](https://user-images.githubusercontent.com/77714043/212494532-cdb8f1b0-421a-4e0a-96a5-cd048f4ac2ef.png)

2. Click Manage Plugins 

![image](https://user-images.githubusercontent.com/77714043/212494541-7f281160-9c25-4ea0-8e84-bf0a29a6dd55.png)

3. Click Available (ตอนยังไม่เคยโหลดจะอยู่ในนี้) -> Select SonarQube Scanner for Jenkins -> Click Install without restart 

![image](https://user-images.githubusercontent.com/77714043/212494553-c809f305-48c9-4d82-9eca-692bc9c3b0f1.png)

## Setup SonarQube Server in Jenkins
- https://jenkins.clicknext.com/ <br>
**Steps:** <br>
1. Click Manage Jenkins 

![image](https://user-images.githubusercontent.com/77714043/212494558-96e95907-bd53-40e1-8bf0-fa75afd37ad8.png)


2. Click Configure System 

![image](https://user-images.githubusercontent.com/77714043/212494560-0e153ec7-b907-44e3-947e-10529bb2b980.png)

### In Jenkins Part: SonarQube servers
3. Click Add SonarQube 

![image](https://user-images.githubusercontent.com/77714043/212494567-002d1d0a-38e6-47f0-945a-a92e829516a0.png)

4. Input Name & Server URL (SonarQube) -> Click Add -> Select Jenkins to create credentials for SonarQube 

![image](https://user-images.githubusercontent.com/77714043/212494571-e7b90df8-01f9-47a4-83e9-fff4cbb60cd3.png)

5. Select Type: Secret Text -> Input all about detail (secret: token from sonar) 

![image](https://user-images.githubusercontent.com/77714043/212494578-172bbb0c-c3a1-4113-ad0d-1017b7ead417.png)

**SonarQube** <br>
5.1 Click My Account 

![image](https://user-images.githubusercontent.com/77714043/212494585-0fe43ae4-8289-46c7-a63e-ea29299215fe.png)

5.2 Click Security 

![image](https://user-images.githubusercontent.com/77714043/212494600-ce2efba0-4faf-48f6-9d09-2596d19ee75e.png)

5.3 Input Name -> Select Type: Global Analysis Token -> Select Expires in: No Expiration -> Click Generate <br>

![image](https://user-images.githubusercontent.com/77714043/212494611-b94d93b0-56fc-4504-ac18-66b525670fc7.png)

![image](https://user-images.githubusercontent.com/77714043/212494619-ba2c9762-3da5-4b51-be0c-c4771ad7af66.png)

**Jenkins** <br>
6. Click Save & Apply -> Completed. 

![image](https://user-images.githubusercontent.com/77714043/212494630-e9a4d7c5-7485-48ea-aa9f-b8319018c2ef.png)

### In Jenkins Part: Global properties
7. Setup path: ${JENKINS_HOME}/tools เป็น path สำหรับเก็บ SonarQube Scanner (hudson.plugins.sonar.SonarRunnerInstallation)

![image](https://user-images.githubusercontent.com/77714043/212494641-c4f1a848-86d1-48de-878b-68f12b6d3b7c.png)


## Setup SonarQube Scanner in Jenkins
**Steps:**
1. Click Manage Jenkins <br>

![image](https://user-images.githubusercontent.com/77714043/212494653-d1d4938a-b7c9-4f53-b377-55f13e7e46e9.png)

2. Click Global Tools Configuration <br>

![image](https://user-images.githubusercontent.com/77714043/212494658-945d0783-202f-43a3-b467-3b4de3ff0b23.png)

3. Part: SonarQube Scanner -> Click SonarQube Scanner Installations..<br>

![image](https://user-images.githubusercontent.com/77714043/212494663-bd00da5c-27f1-4dea-9d84-291bc0b69e3d.png)

4. Input all about detail of SonarQube Scanner -> Click Save & Apply <br>

![image](https://user-images.githubusercontent.com/77714043/212494671-1785914a-d47c-4d08-adee-12269f3a8c96.png)



## Jenkinsfile
- Stage of SonarQube 
- Save file บน vscode แล้ว Upload file (git push) ขึ้น GitLab ที่เหลือ Jenkins จะจัดการต่อเอง
```
        stage('SonarQube analysis') {
            steps {
                script {
                    def sonarScanner = tool 'sonar-scan'    // sonarqube scanner
                    withSonarQubeEnv('sonarqube') {         // sonarqube server
                        sh """
                            echo ${sonarScanner}
                            ${sonarScanner}/bin/sonar-scanner \
                            -D sonar.projectKey=${SONAR_PROJECT} \
                            -D sonar.projectName=${SONAR_PROJECT}
                        """
                    }
                }
            }   
        }
        stage("Quality Gate") {
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
```

## Jenkinsfile (All)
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
        SONAR_PROJECT = 'test-sonarqube'
    }

    agent any

    stages {
        stage('Auth Google Cloud') {
            steps {
                sh "${GCLOUD} auth activate-service-account --key-file=$GOOGLE_SERVICE_ACCOUNT"
                sh "${GCLOUD} auth print-access-token | docker login -u oauth2accesstoken --password-stdin https://${LOCATION}"
            }
        }
        stage('SonarQube analysis') {
            steps {
                script {
                    def sonarScanner = tool 'sonar-scan'    // sonarqube scanner
                    withSonarQubeEnv('sonarqube') {         // sonarqube server
                        sh """
                            echo ${sonarScanner}
                            ${sonarScanner}/bin/sonar-scanner \
                            -D sonar.projectKey=${SONAR_PROJECT} \
                            -D sonar.projectName=${SONAR_PROJECT}
                        """
                    }
                }
            }   
        }
        stage("Quality Gate") {
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        stage('Build image') {
            steps {
                sh "docker build -t ${LOCATION}/${PROJECT_ID}/${REPOSITORY}/${IMAGE_NAME}:${BUILD_ID} ${WORKSPACE}/web1/data/front"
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
                    sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'docker ps' "
                    sh "ssh -o 'StrictHostKeyChecking no' root@${VM} '/root/google-cloud-sdk/bin/gcloud auth print-access-token | docker login -u oauth2accesstoken --password-stdin https://${LOCATION}' "
                    sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'docker pull ${LOCATION}/${PROJECT_ID}/${REPOSITORY}/${IMAGE_NAME}:${BUILD_ID}'"
                }
            }
        }
        stage('Edit docker-compose') {
            steps {
                sshagent(credentials : ['pk-key']) {
                    sh "sed -i s/tag_version/${BUILD_ID}/ docker-compose.yaml"
                    sh "scp docker-compose.yaml root@27.254.99.191:/root/trr-mgnt/docker-compose.yaml"
                    sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'cd /root/trr-mgnt && docker-compose down ' "
                    sh "ssh -o 'StrictHostKeyChecking no' root@${VM} 'cd /root/trr-mgnt && docker-compose up -d ' "
                }
            }
        }
    }
}

```


## Note:
- อย่าลืมทำ webhook ระหว่าง jenkins และ sonarqube ก่อน ไม่งั้นจะติดสถานะ pending อยู่อย่างนั้นใน jenkins

## Reference
- https://docs.sonarqube.org/latest/analysis/scan/sonarscanner-for-jenkins/ (SobarQube Scanner for jenkins)
- https://grishabh1992.medium.com/jenkins-with-sonarqube-for-nodejs-582385f5f076 (Webhook Jenkins & SonarQube)
- https://docs.sonarqube.org/latest/user-guide/user-token/ (SonarQube Token)
- https://stackoverflow.com/questions/62876686/how-to-setup-sonarqube-scanner-in-jenkins-for-a-js-ts-react-project (SonarQube Scanner)
- https://issues.jenkins.io/browse/JENKINS-61474 (SonarQube Scanner fails with nullPointerException)