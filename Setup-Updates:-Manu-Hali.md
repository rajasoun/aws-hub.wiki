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

![image](https://user-images.githubusercontent.com/94919578/169972226-5627faf8-dfee-4d6d-834c-051407a8cbd5.png)

![image](https://user-images.githubusercontent.com/94919578/169972491-b8365b37-0617-48e8-9e76-63d10204e304.png)

### 2. Development Setup

**1. Open folder in a container**

**2.Open Terminal in visual studio code and run**

```
/workspaces/tests/system/e2e_tests.sh
ci-cd config-prerequisite
```

<u>output</u>

![image](https://user-images.githubusercontent.com/94919578/169974993-8f2122e4-2b7f-4c00-8076-01ca1a265039.png)

![image](https://user-images.githubusercontent.com/94919578/169975133-23f91b9f-ca0d-4be0-a59a-b6578cc2cd7d.png)

![image](https://user-images.githubusercontent.com/94919578/169975210-fa7105d9-d5ef-4e91-ab5f-7042225d6126.png)

### 3. Configure gpg, pass and aws-vault

**1. Generate a new GPG private key. (Optional if you already have a GPG key setup and trusted on the system)**

<u>command</u>

```
generate_gpg_keys
```

<u>output</u>

![image](https://user-images.githubusercontent.com/94919578/169976832-efe55869-38d1-40c0-9b8a-6ff00846ab39.png)

**2. Initialize the password-storage DB using the GPG public key ID or the associated email**

<u>command</u>

```
gpg2 --list-keys
init_pass_store
```

<u>output</u>

![image](https://user-images.githubusercontent.com/94919578/169977391-5a83c273-8529-4aeb-bee1-5bfe3c257e40.png)

![image](https://user-images.githubusercontent.com/94919578/169977500-bf8e3238-5b06-41b3-a084-9bc7c81196fc.png)

**3. Configure aws-vault through wrapper**

<u>command</u>

```
aws-env
```

<u>output</u>

![image](https://user-images.githubusercontent.com/94919578/169977859-7f35786a-142c-4601-b68f-edb6d33280a9.png)

### 4. Start the Server

<u>command</u>

