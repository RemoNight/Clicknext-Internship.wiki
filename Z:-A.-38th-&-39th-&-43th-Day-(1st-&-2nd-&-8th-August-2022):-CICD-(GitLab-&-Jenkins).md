## Make a connection between Jenkins & GitLab

Steps:
1. Create Repository on GitLab
2. Do GitLab part until step 3 and Jump to Jenkins part
3. Do Jenkins until complete and Jump to do GitLab part again (step 4)

## GitLab
**Steps:**
1. Create repository (New project) <br>

![image](https://user-images.githubusercontent.com/77714043/212492959-9db85bca-69fe-423b-86e7-60245022d66f.png)

2. Select: Create blank project <br>

![image](https://user-images.githubusercontent.com/77714043/212492967-703bb693-b49e-4475-81f3-4f0f5108608c.png)

3. Fill in the info <br>

![image](https://user-images.githubusercontent.com/77714043/212492971-ba40d96a-c23b-4452-9b8b-c3fe997468bb.png)

4. Setting in repository of project: Select Integrations <br>

![image](https://user-images.githubusercontent.com/77714043/212492978-40b13874-745c-472a-af62-f8272269eb2d.png)

5. Add an integration -> Select Jenkins <br>

![image](https://user-images.githubusercontent.com/77714043/212492984-0551f842-97a5-4df4-8d7e-c305b50030e0.png)

6. Fill in the info about Jenkins (Username & Password for login jenkins)

![image](https://user-images.githubusercontent.com/77714043/212492989-d540b856-deb1-40c8-b20c-02cbb97ddec2.png)

7. Click Test Settings -> Connection successful (If error: Connection failed) <br>
8.  Connection between GitLab & Jenkins Successful. (Completed)



### Jenkins
**Steps:**
1. Create New Item <br>

![image](https://user-images.githubusercontent.com/77714043/212493000-cb9a58e4-7ad8-44a5-9ab1-b0c14643513a.png)

2. Enter an item name & Select Multibranch pipeline -> OK <br>

![image](https://user-images.githubusercontent.com/77714043/212493005-91012f15-f803-4f99-8220-42ca9403cb17.png)

3. Branch Sources -> Select Git <br>

![image](https://user-images.githubusercontent.com/77714043/212493013-a15cab15-189b-4b0c-a295-16f2bb678d30.png)

4. Input: GitLab Repository URL (Link GitLab URL) <br>

![image](https://user-images.githubusercontent.com/77714043/212493026-369110d7-d1f6-495e-a8c5-dba6545b2029.png)

5. Part Credentials: Select Jenkins <br>

![image](https://user-images.githubusercontent.com/77714043/212493031-85c7ec55-54e0-439d-b4c3-75acb204964b.png)

6. Fill in the info about GitLab (Username & Password for login GitLab) <br>

![image](https://user-images.githubusercontent.com/77714043/212493036-9c89f8b6-132c-481f-93b2-e24814058415.png)

7. Select: Filter by name (with regular expression) -> Save <br>

![image](https://user-images.githubusercontent.com/77714043/212493041-f8d87e0f-1702-44ad-9da5-bf56fdc7bf19.png)

![image](https://user-images.githubusercontent.com/77714043/212493048-7e68f5cb-405e-4661-9585-f133c494eed6.png)

8. Completed <br>

![image](https://user-images.githubusercontent.com/77714043/212493055-1807b231-6cf5-4fc8-b752-4fc583234b9a.png)
