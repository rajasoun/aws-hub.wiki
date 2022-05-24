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

Output:

![image](https://user-images.githubusercontent.com/98005780/170027387-115d5fed-88d7-4cea-8588-1e078c0bc531.png)

![image](https://user-images.githubusercontent.com/98005780/170027640-8df7a250-215f-4eb1-b772-fcb3030d377a.png)

![image](https://user-images.githubusercontent.com/98005780/170027755-f41ef912-5469-4794-92d2-e66374b37684.png)


-------------------------------------------------------------------------------------------------------------------------

### 2. Development Setup

**1. Open folder in a container**

**2.Open Terminal in visual studio code and run**

```
/workspaces/tests/system/e2e_tests.sh
ci-cd config-prerequisite
```

Output:

![image](https://user-images.githubusercontent.com/98005780/170028282-3181e962-cc9b-480c-8b37-26f3b40e48d6.png)

![image](https://user-images.githubusercontent.com/98005780/170028465-dc32de94-995e-4a5c-84a8-cf3979d8cf66.png)

![image](https://user-images.githubusercontent.com/98005780/170028839-69cd9ff4-f0ef-4d82-b5c2-edcb6a7089c3.png)



-------------------------------------------------------------------------------------------------------------------------

### 3. Configure gpg, pass and aws-vault

**1. Generate a new GPG private key. (Optional if you already have a GPG key setup and trusted on the system)**

command:

```
generate_gpg_keys
```

Output:

![image](https://user-images.githubusercontent.com/98005780/170028667-3812df39-b324-4855-aa85-b430cad865bd.png)

-------------------------------------------------------------------------------------------------------------------------

**2. Initialize the password-storage DB using the GPG public key ID or the associated email**

<u>command</u>

```
gpg2 --list-keys
init_pass_store
```

<u>output</u>

![image](https://user-images.githubusercontent.com/94919578/169977391-5a83c273-8529-4aeb-bee1-5bfe3c257e40.png)

![image](https://user-images.githubusercontent.com/94919578/169977500-bf8e3238-5b06-41b3-a084-9bc7c81196fc.png)

-------------------------------------------------------------------------------------------------------------------------

**3. Configure aws-vault through wrapper**

<u>command</u>

```
aws-env
```

<u>output</u>

![image](https://user-images.githubusercontent.com/94919578/169977859-7f35786a-142c-4601-b68f-edb6d33280a9.png)

![image](https://user-images.githubusercontent.com/94919578/169979033-7cb1507f-5982-4174-8872-96bf97a7b0a3.png)

-------------------------------------------------------------------------------------------------------------------------

### 4. Start the Server

**1. In Visual Studio Terminal , start the server**

<u>command</u>

```
go mod tidy
aws-env go run main.go start
```

<u>output</u>

![image](https://user-images.githubusercontent.com/94919578/169979267-6f9176b5-9033-4818-9d53-b3a204e27694.png)

![image](https://user-images.githubusercontent.com/94919578/169980440-86700924-5490-486a-84a5-3d3c7cc593c0.png)

-------------------------------------------------------------------------------------------------------------------------

**2. In another terminal, query the rest end point**

<u>command</u>

```
AWS_PROFILE=<profile_name>
http localhost:3000/aws/iam/account 'profile:$AWS_PROFILE'
```

<u>output</u>

![image](https://user-images.githubusercontent.com/94919578/169980584-1c531d76-5135-47d9-9faa-1645953c548c.png)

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
