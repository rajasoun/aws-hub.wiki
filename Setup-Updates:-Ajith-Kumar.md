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

<img width="573" alt="Screenshot 2022-05-24 at 12 20 52 PM" src="https://user-images.githubusercontent.com/102589729/169966910-927dbc6f-015d-4938-b908-c2b0d5ce4759.png">

* Error Message -- 

```
Error response from daemon: invalid mount config for type "bind": bind source path does not exist: /Users/ajit/workspace/aws-hub/.devcontainer/.store. 
```

```
Error: Command failed: docker run --sig-proxy=false -a STDOUT -a STDERR --mount type=bind,source=/Users/ajit/workspace/aws-hub,target=/workspaces/aws-hub,consistency=cached --mount source=/var/run/docker.sock,target=/var/run/docker.sock,type=bind --mount source=/Users/ajit/workspace/aws-hub/.devcontainer/.aws,target=/home/vscode/.aws,type=bind --mount source=/Users/ajit/workspace/aws-hub/.devcontainer/.store,target=/home/vscode/.password-store,type=bind --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker-host.sock --mount type=volume,src=vscode,dst=/vscode -l vsch.local.folder=/Users/ajit/workspace/aws-hub -l vsch.quality=stable --cap-add=SYS_PTRACE --security-opt seccomp=unconfined --init --cap-add SYS_PTRACE --security-opt seccomp=unconfined --entrypoint /bin/sh vsc-aws-hub-962fb78fb975e5b05567ac8300e39c19-features -c echo Container started
```

```
Command failed: /Applications/Visual Studio Code.app/Contents/MacOS/Electron /Users/ajit/.vscode/extensions/ms-vscode-remote.remote-containers-0.234.0/dist/spec-node/devContainersSpecCLI.js up --user-data-folder /Users/ajit/Library/Application Support/Code/User/globalStorage/ms-vscode-remote.remote-containers/data --container-data-folder .vscode-server/data/Machine --container-system-data-folder /var/vscode-server --workspace-folder /Users/ajit/workspace/aws-hub --workspace-mount-consistency cached --id-label vsch.local.folder=/Users/ajit/workspace/aws-hub --id-label vsch.quality=stable --log-level debug --log-format json --config /Users/ajit/workspace/aws-hub/.devcontainer/devcontainer.json --default-user-env-probe loginInteractiveShell --mount type=volume,source=vscode,target=/vscode,external=true --skip-post-create --update-remote-user-uid-default on --mount-workspace-git-root true
```