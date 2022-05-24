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