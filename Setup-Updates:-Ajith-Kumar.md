## 1.Pre-Requisites

**Step: [1.1] Clean start**

<u>Command Executed:</u>

```
wget -O- -q https://raw.githubusercontent.com/rajasoun/aws-toolz/main/all-in-one/speed.sh | bash
cd ~/workspace
git clone https://github.com/rajasoun/aws-hub
cd aws-hub
git checkout develop
git pull --rebase
touch .dev
code .
```

<u>Output:</u>

<img width="573" alt="Screenshot 2022-05-24 at 12 13 11 PM" src="https://user-images.githubusercontent.com/102589729/169966097-f5223de3-1c3e-4c22-b619-16ccf13239cc.png">

<img width="573" alt="Screenshot 2022-05-24 at 12 12 43 PM" src="https://user-images.githubusercontent.com/102589729/169966130-cb4464cd-8201-4f5c-862a-906f03ae3687.png">


## 2.Development Setup 

**Step: [2.1] Opening in a container**

<u>Output:</u>

<img width="573" alt="Screenshot 2022-05-24 at 1 04 00 PM" src="https://user-images.githubusercontent.com/102589729/169976174-22e0e50e-868d-4824-a726-538bfc6ba629.png">


**Step: [2.3] automated test of the setup**

<u>Command Executed:</u>

```
/workspaces/tests/system/e2e_tests.sh
```
<u>Output:</u>

<img width="573" alt="Screenshot 2022-05-24 at 1 14 11 PM" src="https://user-images.githubusercontent.com/102589729/169976864-6862a5da-70e4-4b0c-bad2-6ed55023d237.png">

**Step: [2.4] configure gpg, pass and aws-vault for AWS Programatic access via API**

<u>Command Executed:</u>

```
ci-cd config-prerequisite
```

<u>Output:</u>

<img width="573" alt="Screenshot 2022-05-24 at 1 17 46 PM" src="https://user-images.githubusercontent.com/102589729/169977795-dbb4c2fa-b497-4104-bcf1-b659ad9499f9.png">


## 3.Configure gpg, pass and aws-vault

**Step: [3.1] Gentrate gpg Keys** 

<u>Command Executed:</u>
```
generate_git_config
```
<u>Output:</u>

 
<img width="621" alt="Screenshot 2022-05-24 at 1 25 07 PM" src="https://user-images.githubusercontent.com/102589729/169979478-4a98f6b2-2198-48ef-80f2-692e407aa9c3.png">


<u>Command Executed:</u>
```
gssh_config
```
<u>Output:</u>

<img width="808" alt="Screenshot 2022-05-24 at 1 28 24 PM" src="https://user-images.githubusercontent.com/102589729/169980085-0e1e9c50-0a94-49a3-a3b2-09ae87740cf2.png">


<u>Command Executed:</u>
```
generate_gpg_keys
```
<u>Output:</u>

<img width="808" alt="Screenshot 2022-05-24 at 1 30 53 PM" src="https://user-images.githubusercontent.com/102589729/169980580-9708ec5d-5fd7-4461-acdb-20d954428642.png">

**Step: [3.2] Initialize the password-storage DB using the GPG public key ID or the associated email**


<u>Command Executed:</u>
```
gpg2 --list-keys
```
<u>Output:</u>

<img width="808" alt="Screenshot 2022-05-24 at 1 32 01 PM" src="https://user-images.githubusercontent.com/102589729/169980836-c476efc9-20a6-4a58-b4de-e3762820dd80.png">

<u>Command Executed:</u>
```
init_pass_store
```
<u>Output:</u>

<img width="808" alt="Screenshot 2022-05-24 at 1 33 17 PM" src="https://user-images.githubusercontent.com/102589729/169981127-d379d4cb-3686-474e-949d-16ddc4409dd8.png">

**Step: [3.3] Configure aws-vault through wrapper**

<u>Command Executed:</u>
```
aws-env
```
<u>Output:</u>

<img width="440" alt="Screenshot 2022-05-24 at 1 38 32 PM" src="https://user-images.githubusercontent.com/102589729/169982195-04f3df7b-f340-4757-a566-c8dadd6ecf87.png">


## 4.Start Server

** Step [4.1] in Visual Studio Terminal , start the server**

<u>Command Executed:</u>

```
go mod tidy
aws-env go run main.go start
```

<u>Output:</u>

<img width="561" alt="Screenshot 2022-05-24 at 1 58 39 PM" src="https://user-images.githubusercontent.com/102589729/169986376-60221936-b0c0-427b-be64-aad0ba083cfc.png">

<img width="598" alt="Screenshot 2022-05-24 at 1 59 28 PM" src="https://user-images.githubusercontent.com/102589729/169986607-5699baf1-c778-49e4-9cca-c8202ba0d287.png">


**Step: [4.2] In another terminal, query the rest end point**

<u>Command Executed:</u>

```
AWS_PROFILE=<profile_name>
http localhost:3000/aws/iam/account 'profile:$AWS_PROFILE'
```

<u>Output:</u>

<img width="598" alt="Screenshot 2022-05-24 at 2 02 31 PM" src="https://user-images.githubusercontent.com/102589729/169987203-4d2a9ef3-7a5b-4d16-a893-02a5f02aab2b.png">

<img width="743" alt="Screenshot 2022-05-24 at 2 04 39 PM" src="https://user-images.githubusercontent.com/102589729/169987629-8b1a7eaf-f1bf-46da-bd89-03fb78f3e0b0.png">

## 5. aws-Identity

<u>Command Executed:</u>

```
aws-whoami <aws_profile>
```
<u>Output:</u>

<img width="743" alt="Screenshot 2022-05-24 at 2 07 45 PM" src="https://user-images.githubusercontent.com/102589729/169988251-2ece8133-a554-453f-8a0a-27f003b61aa8.png">

## 6.AWS Consolidated Bill for Current month using aws-vault

**Step: [6.1] Get Identity by account. Select aws-vault**

<u>Command Executed:</u>
```
/workspaces/tools/all_bills.sh
```
<u>Output:</u>

<img width="743" alt="Screenshot 2022-05-24 at 2 09 56 PM" src="https://user-images.githubusercontent.com/102589729/169988867-7f87a7af-f72f-4693-ad43-864f870742c9.png">


**Step: [6.2] View Bill**

<u>Command Executed:</u>
```
column -t -s,  /tmp/reports/aws-cost-hub/aws-cli/bill.csv
```
<u>Output:</u>

<img width="749" alt="Screenshot 2022-05-24 at 2 14 31 PM" src="https://user-images.githubusercontent.com/102589729/169989839-9a23849d-9daa-4127-a504-cad901898805.png">

