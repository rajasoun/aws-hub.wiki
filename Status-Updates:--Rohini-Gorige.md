## Pre-Requisites

Windows Laptop - Refer to [win10x-onboard](https://github.com/rajasoun/win10x-onboard/blob/main/README.md)

### 1. Clean Start

#### Windows

```sh
cd ~\workspace\win10x-onboard/
git pull --rebase
.\e2e.ps1 bash-it
nix/assist.sh bash-setup
nix/assist.sh clean
nix/assist.sh speed-test
cd ~/workspace
git clone https://github.com/rajasoun/aws-hub
cd aws-hub
git checkout develop
git pull --rebase
touch .dev
code .
```

<u>Output</u>

<img width="420" alt="setup 1" src="https://user-images.githubusercontent.com/102786626/170126134-a2294cea-bcce-46ff-841b-0f89902fdb4b.PNG">

<img width="466" alt="setup 2" src="https://user-images.githubusercontent.com/102786626/170126436-2d63b28d-2446-4592-a23f-c0c34c53d979.PNG">

-------------------------------------------------------------------------------------------------------------------------

### 2. Development Setup

**1. Open folder in a container**

**2.Open Terminal in visual studio code and run**

```
/workspaces/tests/system/e2e_tests.sh
ci-cd config-prerequisite
```

<u>output</u>

<img width="486" alt="part 1" src="https://user-images.githubusercontent.com/102786626/170127598-8d6f6af9-9ccb-4148-ada9-f10f9b55f46d.PNG">


<img width="431" alt="part 2" src="https://user-images.githubusercontent.com/102786626/170127945-c52dd0c4-2e82-4a7e-ab02-7c8c59307420.PNG">


<img width="399" alt="part 1 1" src="https://user-images.githubusercontent.com/102786626/170128546-f959f6bd-6fda-4b0e-8112-a29e90073586.PNG">


<img width="823" alt="part 1 2" src="https://user-images.githubusercontent.com/102786626/170129003-0319124c-81cc-4557-a44b-4556317ddf4e.PNG">



-------------------------------------------------------------------------------------------------------------------------

### 3. Configure gpg, pass and aws-vault

**1. Generate a new GPG private key. (Optional if you already have a GPG key setup and trusted on the system)**

<u>command</u>

```
generate_gpg_keys
```

<u>output</u>

<img width="820" alt="part 1 3" src="https://user-images.githubusercontent.com/102786626/170129232-dc7d2533-1bfd-4a5e-9b09-1da75b19e37a.PNG">


-------------------------------------------------------------------------------------------------------------------------

**2. Initialize the password-storage DB using the GPG public key ID or the associated email**

<u>command</u>

```
gpg2 --list-keys
init_pass_store
```

<u>output</u>


<img width="503" alt="part 2 1" src="https://user-images.githubusercontent.com/102786626/170130428-e895ed49-5572-401d-9893-61b07e5cf3a9.PNG">


<img width="578" alt="part 1 4" src="https://user-images.githubusercontent.com/102786626/170129473-f9d0bdd6-de3c-48d2-a607-f9c078322280.PNG">

-------------------------------------------------------------------------------------------------------------------------

**3. Configure aws-vault through wrapper**

<u>command</u>

```
aws-env
```

<u>output</u>

<img width="525" alt="part 1 5" src="https://user-images.githubusercontent.com/102786626/170129943-5b6217a8-fe98-4adf-856c-e2d272bc4754.PNG">

<img width="428" alt="part 2 2" src="https://user-images.githubusercontent.com/102786626/170130981-d40b2c24-513f-4d0e-9437-8f630df910aa.PNG">

-------------------------------------------------------------------------------------------------------------------------

### 4. Start the Server

**1. In Visual Studio Terminal , start the server**

<u>command</u>

```
go mod tidy
aws-env go run main.go start
```

<u>output</u>

<img width="408" alt="3 1" src="https://user-images.githubusercontent.com/102786626/170131169-4f142409-e90f-43f3-8a0c-e68d21484b7f.PNG">


<img width="516" alt="part 2 3" src="https://user-images.githubusercontent.com/102786626/170181282-554e24d0-b3ce-4a4d-b305-341357919b8b.PNG">


-------------------------------------------------------------------------------------------------------------------------

**2. In another terminal, query the rest end point**

<u>command</u>

```
AWS_PROFILE=<profile_name>
http localhost:3000/aws/iam/account 'profile:$AWS_PROFILE'
```

<u>output</u>


<img width="591" alt="part 4" src="https://user-images.githubusercontent.com/102786626/170181108-9c212394-e01a-41f5-9566-ce1ebaff552e.PNG">


-------------------------------------------------------------------------------------------------------------------------

### 5. aws-identity

**Get your aws Identity by account**

<u>command</u>

```
aws-whoami <aws_profile>
```

<u>output</u>

![image](https://user-images.githubusercontent.com/94919578/169981342-9c1efba6-57c2-4a92-9894-761ea4fa2d42.png)

-------------------------------------------------------------------------------------------------------------------------

### 6. AWS Consolidated Bill for Current month using aws-vault

**1. Get Identity by account. Select aws-vault**
 
<u>command</u>

```
/workspaces/tools/all_bills.sh
```

<u>output</u>

![image](https://user-images.githubusercontent.com/94919578/169982552-81061a8f-7fc3-4850-ab55-2879a571507a.png)

-------------------------------------------------------------------------------------------------------------------------

**2. view your aws bill**

<u>command</u>

```
column -t -s,  /tmp/reports/aws-cost-hub/aws-cli/bill.csv
```

<u>output</u>

![image](https://user-images.githubusercontent.com/94919578/169992901-9d6ba19b-7537-4b2b-9025-f66d0f16f1bd.png)

-------------------------------------------------------------------------------------------------------------------------
