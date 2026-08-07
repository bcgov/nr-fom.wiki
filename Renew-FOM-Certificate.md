## Quick summary of the process:
- Run [Derek's script](https://github.com/bcgov/quickstart-openshift-helpers/blob/main/cert-setup/csr_generator.sh) to generate the CSR file
- Create a service desk ticket, attach that CSR file
- Wait service desk to send the new certificates
- Copy the new certificates and private key into the existing routes config in Openshift
- Verify the certificates are updated

- Note: 
  * FOM only need to update on PROD route.
  * The certs the Service Desk return may contains few root/chain certs and the name may be different.
    The main one is usually named "**fom.nrs.gov.bc.ca.pem**" and the immediate issuer (CA Certificate) could be named "**Entrust OV TLS Issuing RSA CA 2.pem**" or similar.
    If unsured, can use openssl to verify: `openssl x509 -in "fom.nrs.gov.bc.ca.pem" -noout -issuer -subject -dates -ex`.
    If will output like following:
    
    <img width="1179" height="105" alt="image" src="https://github.com/user-attachments/assets/6cce4c3e-4d31-4ce4-a1f0-06efc09d1c58" />


## Detailed Documentation:
- Create a certificate request file (CSR)
   Derek has a script to auto generate that: https://github.com/bcgov/quickstart-openshift-helpers/blob/main/cert-setup/csr_generator.sh  
   To run the script:  
        - clone the repo `git clone https://github.com/bcgov/quickstart-openshift-helpers.git`  
        - go to the script directory `cd cert-setup`  
        - run the script `sh csr_generator.sh` and provide our domain `fom-test.nrs.gov.bc.ca` in the popup questions   
   The script will generate two files: `fom-test.nrs.gov.bc.ca.csr` and `fom-test.nrs.gov.bc.ca.key`  
- Create a service desk ticket: https://apps.nrs.gov.bc.ca/int/jira/servicedesk/customer/portal/1, follow the template shown from the script, attach the CSR file to the service desk request, and keep the key file safe (don't share the key file with anyone)
![Image](https://github.com/bcgov/nr-fom/assets/23131735/eaf2e263-6d68-4b8b-84bc-3ad51a95133f)
- Once service desk picked it up, they will create a ticket on their side to apply for the new certificate, we just need to wait for their response
- Service desk will send the new certificate through the email, it should include two files `fom.nrs.gov.bc.ca.pem` and `Entrust OV TLS Issuing RSA CA 2.pem`
- Rename the two files to `fom.nrs.gov.bc.ca.cert` and `Entrust OV TLS Issuing RSA CA 2.ca-cert`. You will need the private key file as well (this was generated when you created the CSR file in step 1)
- If this is the first time you get the certificate, please use [Derek's script](https://github.com/bcgov/quickstart-openshift-helpers/blob/main/cert-setup/install_cert.sh) to install it to your Openshift namespace. Make sure you have the cert files and the key file in the same directory
    - Login to the Openshift namespace through oc command
    - Select your namespace `oc project [namespace]`
    - Run the script `sh install_cert.sh`, and provide the domain `fom-test.nrs.gov.bc.ca` and service name (can be found in the namespace under Administration view -> Networking -> Services)
- If this is for renewing certificate, we can either copy the new certificate to the existing routes or create a new route using oc command
    - First option: Copy the new certificate and key
        - Go to your Openshift namespace, Administration view -> Networking -> Routes
        - Select the route that needs the certificate, and click "Edit Route"
           ![Image](https://github.com/bcgov/nr-fom/assets/23131735/e9965f6c-470c-444a-9dcb-e7fc248404a6)
        - Copy the `fom.nrs.gov.bc.ca.cert` to the **Certificate** section, `fom.nrs.gov.bc.ca.key` to the **Key** section, and `Entrust OV TLS Issuing RSA CA 2.ca-cert` to the **CA certificate** section
        - Save the changes and verify the certificate is updated
     - Second option: Update certificate through oc command, make sure you have the cert files and the key file in the same directory
         - Backup your existing routes, you can download the yml files from Openshift namespace, Administration view -> Networking -> Routes -> YML
         - Remove your existing route from Openshift namespace
         - Login to the Openshift namespace through oc command
         - Select your namespace `oc project [namespace]`
         - Run the script `sh install_cert.sh`, and provide the domain `fom-test.nrs.gov.bc.ca`, service name `fom-test-public` and the path. Or you can also run this command directly, for example
         """
         oc create route edge --service=fom-test-public --cert=fom-test.nrs.gov.bc.ca.cert  --key=fom-test.nrs.gov.bc.ca.key --ca-cert=new_cert.ca-cert --hostname=fom-test.nrs.gov.bc.ca --path=/public fom-test-public
         """

Note: To run the script on Mac, comment out the lines where it has `${ACCEPT^}`. It's just trying to check capital letter "Y", just type "y" for all the questions while running the script

- To verify certificate is updated, checking on the browser is the easiest way:
![image](https://github.com/bcgov/nr-fom/assets/81595625/27ed6415-b749-4b27-a92b-6d3e12637a59)

## Troubleshooting:
#### Next PROD deployment stuck on route
- Error from pipeline when deploying: **`metadata.resourceVersion: Invalid value: 0x0: must be specified for an update`**
  
  This seems to happen if certificate was updated from command-lines (not from OpenShift console). The route is updated successful but this error only shows up during the next Github Action deployment to PROD.
  <img width="1066" height="151" alt="image" src="https://github.com/user-attachments/assets/1425b8b3-6bd2-41d7-a10d-9e4c2548d4d8" />
  The cause seems to be the 'command' used to update the route, OpenShift automatically adds an route annotation - `kubectl.kubernetes.io/last-applied-configuration` which previously was not in the deployment template that cause Github Action uses the template to run deployment failure.

  The fix -
  * Simply remove this additional annotation from all OpenShift routes previously updated. Then run the deployment again and it should unblock pipeline and run successfully.
  <img width="650" height="300" alt="image" src="https://github.com/user-attachments/assets/bab6935a-fb57-4736-b354-6acccf2dd5ec" />

