# How to link your Purdue Cluster drive to the vscode

this page will explain you how to link your Purdue Cluster to the vscode smoothly.
Visual Studio Code (VS Code) is a free, open-source, and cross-platform source code editor developed by Microsoft. It is known for its lightweight nature and powerful features, making it a popular choice for developers across various programming languages and disciplines. 


## step 1. set up the vscode
### 1.1 Download vscode
https://code.visualstudio.com/
once you open the vscode, find 'Extentions' from the left vertical pane or press [ctrl+shift+x].

<img width="1204" height="804" alt="image" src="https://github.com/user-attachments/assets/2e0dc2e5-55ad-4e98-9919-6f6de7910159" />


### 1.2 Install the SSH plugin
From the extentions search bar, search SSH and download [Remote - SSH] extention.
<img width="1204" height="804" alt="image" src="https://github.com/user-attachments/assets/62300020-0034-46e3-83e6-a4be6cfd0c7f" />
once the download is done, you will see the [Remote Explorer] on the left vertical pane.
click in and you will see extended left pane. hover your mouse to the 'SSH' bar under [REMOTES (TUNNELS/SSH)]. Do you see '+' button on the rightside of the 'SSH'? Yes, click it!

<img width="1208" height="808" alt="image" src="https://github.com/user-attachments/assets/34bde4e7-9e41-4afe-a5ae-b445470e2b7f" />

On the top of the vscode window, you will be asked to input some info related to your SSH connection. Input info after reading vscode's direction carefully. Examples are below:
- ssh [your Purdue Career ID]@[Cluster Name].rcac.purdue.edu
  ssh yang2309@negishi.rcac.purdue.edu
- select the default ssh configuration file from the given list (usually the first one)
- let's access to the cluster. the password is pin comma push code you set [XXXX,push].


### 1.3 Extra steps to make your life easier
- you can use ssh-public key to make your access easy and fast. Thanks to Purdue IT, they are providing how to pair your device and cluster easy. check the link below:
  https://www.rcac.purdue.edu/knowledge/scholar/accounts/login/sshkeys

- vscode will not let you run the terminal on the vscode. In this case, you will need Putty (which is simple but powerful ssh connection tool) to play with the command. You can set up your ssh connection like you did on the vscode. If you have your ssh key paired, input your ssh key.
