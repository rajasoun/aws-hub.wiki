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
