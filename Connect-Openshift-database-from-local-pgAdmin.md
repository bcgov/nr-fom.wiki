### **Connect to the openshift database from local**
1. From local terminal, login to Openshift using `oc` command

- To install the `oc` command line tool, you can download it from Openshift namespace
<img width="279" alt="Screen Shot 2024-05-16 at 10 12 12 AM" src="https://github.com/bcgov/nr-fom/assets/23131735/5b8f634d-883a-4dce-87fb-1333db4ab73e">

- To login, you can copy the login command from Openshift namespace
<img width="326" alt="Screen Shot 2024-05-16 at 10 13 28 AM" src="https://github.com/bcgov/nr-fom/assets/23131735/cb1f40ca-b199-4eb8-bcde-3dd3da122f70">

2. Run the following command in the terminal

```
# switch to the namespace
oc project [namespace]
# port forward the pod
oc port-forward [postgres-db-pod] 4200:5432
```

3. Open the PgAdmin on the local

- Right click on servers -> register -> server
<img width="633" alt="Screen Shot 2024-05-16 at 10 16 04 AM" src="https://github.com/bcgov/nr-fom/assets/23131735/22c895b0-26dd-4635-8739-4b4d6dbbd6f3">

- In the popup window, you can give any name you like. Under the connection tab:
    - hostname: you can find this from the terminal when you do port forwarding
        <img width="321" alt="Screen Shot 2024-05-16 at 10 20 06 AM" src="https://github.com/bcgov/nr-fom/assets/23131735/88479fc5-153d-4731-a3b7-3f04cf69ee13">
    - port: 4200
    - username: the database username we used to login to FOM db
    - password: the database password, we can find from Openshift secrets 
<img width="496" alt="Screen Shot 2024-05-16 at 10 20 49 AM" src="https://github.com/bcgov/nr-fom/assets/23131735/0f3ee39b-0d21-42bc-b519-12a37a4f9fc9">

- Fill in the information and click save, the database should be added in pgAdmin

4. Install PostGIS
- Right click the new db you added -> select “Query Tool” and run: `CREATE EXTENSION postgis;`

