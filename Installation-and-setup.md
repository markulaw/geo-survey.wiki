# Setting up the application
The application can be launched in three ways:
- [via Docker containers](#-locally-docker-containers);
- [via Docker images](#-locally-docker-images);
- [through AWS](#aws);

**Default login credentials for the administration panel (/adminPanel):**
- user: admin
- password: adminadmin

After the first login, the password can be changed in the admin panel in the 'PASSWORD CHANGE' section.

![image](https://github.com/markulaw/geo-survey/assets/62136542/55c81390-78c9-45b2-8891-1e456042cf9e)

## <span id="locally-docker-containers"></span> Locally: Docker containers 
- [Debug (local) deployment](#debug-local-deployment)
  - [Application docker-compose deployment](#application-docker-compose-deployment-1)

### <span id="debug-local-deployment"></span>Debug (local) deployment

To make the application available locally for debugging purposes we will:
* deploy the application on local machine using docker-compose;

### <span id="application-docker-compose-deployment-1"></span>Application docker-compose deployment

**Steps to be executed on local machine**
1. Build services' Docker images:
```shell
docker-compose build --no-cache
```

2. Then, run command to start all services:
```shell
docker-compose up -d
```
> The application will be available at: `http://localhost/dashboard`
![image](https://github.com/markulaw/geo-survey/assets/62136542/e80ca15b-5f4b-4b56-bb2a-beca2b5e34d0)


> The admin panel will be available at: `http://localhost/adminPanel`

3. To view services logs run:
```shell
docker-compose logs -f
```

4. Cleanup - to stop and remove all services run:
```shell
docker-compose down
```

## <span id="locally-docker-images"></span> Locally: Docker images 
- [Debug (local) deployment](#debug-local-deployment-img)
  - [Application docker-compose deployment](#application-docker-compose-deployment-1-img)

### <span id="debug-local-deployment-img"></span>Debug (local) deployment

**You can pull images that were previously pushed on github.**

To make the application available locally for debugging purposes we will:
* deploy the application on local machine using docker-compose;

### <span id="application-docker-compose-deployment-1-img"></span>Application docker-compose deployment

**Steps to be executed on local machine**
1. Pull Docker images:
```shell
docker-compose pull 
```
2. Then, run command to start all services:
```shell
docker-compose up -d
```
> The application will be available at: `http://localhost/dashboard`

> The admin panel will be available at: `http://localhost/adminPanel`

3. To view services logs run:
```shell
docker-compose logs -f
```

4. Cleanup - to stop and remove all services run:
```shell
docker-compose down
```

## AWS

- [AWS](#AWS)
  - [Prerequisites](#prerequisites)
  - [Production deployment](#production-deployment)
    - [AWS EC2 deployment](#aws-ec2-deployment)
    - [Application docker-compose deployment](#application-docker-compose-deployment-2)
    - [Cleanup](#cleanup)


### <span id="prerequisites"></span>Prerequisites

Make sure you have:
* AWS account;
* AWS security credentials (`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`) ready;
* Terraform and AWS CLI installed on your local system;
* GitHub personal access tokens allowing you to clone the repository and push images to GitHub Container Registry;


### <span id="production-deployment"></span>Production deployment

To make the application available from the Internet we will:
* deploy a VM in a public cloud using Terraform;
* deploy the application in the VM using docker-compose;

### <span id="aws-ec2-deployment"></span>AWS EC2 deployment


**Steps to be executed on local machine**
1. Export AWS security credentials in the current shell (prepend commands with space to prevent writing to bash history):
```shell 
 export AWS_ACCESS_KEY_ID=<your-access-key-id>
 export AWS_SECRET_ACCESS_KEY=<your-secret-access-key>
```

2. Deploy EC2 instance in AWS:
```shell
cd aws-deployment
terraform apply
```

3. Change permissions of created private key (will be used to SSH into the VM):
```shell
chmod 400 ./ec2-instances.pem
```

4. Get public address of deployed VM:
```shell
terraform show | grep public_dns
```

5. SSH into remote VM using its public address and SSH key:
```shell
ssh -i ec2-instances.pem ubuntu@<ec2-public-dns-from-previous-step>
```

6. Cleanup - to destroy all services created in AWS run commands:
```shell
terraform destroy
rm ./ec2-instances.pem
```

### <span id="application-docker-compose-deployment"></span>Application docker-compose deployment

**Steps to be executed on local machine**
1. Login to GitHub Container Registry:
```shell
 export CR_PAT=<your-personal-access-token>
echo $CR_PAT | docker login ghcr.io -u <username> --password-stdin
```

2. Replace value of `axiosConfig.baseURL` variable in `frontend/src/api/axiosApi.ts` file with current VM public DNS.

3. Build and push services' Docker images to own GitHub Container Registry:
```shell
docker-compose build --no-cache && docker-compose push
```

4. Logout from GHCR:
```shell
docker logout
```

**Steps to be executed on remote VM**
1. After logging into VM clone the repository:
```shell
git clone https://github.com/laurazembrzuska/geosurveys
cd geosurveys
```

2. Then, run command to start all services:
```shell
docker-compose up -d
```
> The application will be available at: `http://<ec2-public-dns>/dashboard`
> The admin panel will be available at: `http://<ec2-public-dns>/adminPanel`

3. To view services logs run:
```shell
docker-compose logs -f
```

4. Cleanup - to stop and remove all services run:
```shell
docker-compose down
```

### <span id="cleanup"></span>Cleanup
**Steps to be executed on remote VM**
1. After logging into AWS EC2 stop and remove all services:
```shell
docker-compose down
```

**Steps to be executed on local machine**
1. Destroy all services created in AWS:
```shell
cd aws-deployment
terraform destroy
rm ./ec2-instances.pem
```