## Prerequisites
### Apply for NYU HPC Account
Just follow the [official guide](https://services.rt.nyu.edu/docs/hpc/getting_started/getting_and_renewing_an_account/). If you are a NYU student, you do need a faculty sponsor to apply for an account.

In addition, you need a project account to request for CPU and GPU allocation. Visit [projects.hpc.nyu.edu](projects.hpc.nyu.edu), and you should find your allocation attribute `slurm_account_name`, e.g. torch_pr_xxxxxxxx.

### Basic Linux commands
The most frequently used Linux commands are covered in [Hammond Liu's HPC Notes](https://abstracted-crime-34a.notion.site/Basic-Command-e8c7524b71344c4aaede6786b451e83a).

If you want to learn more, there are lots of linux beginner guide online. Pick anyone you like, for example the cheat sheet from [GeeksforGeeks](https://www.geeksforgeeks.org/linux-commands-cheat-sheet/). Or just ask chatGPT, it knows everything.

### Vim
Vim is the default text editor in HPC. It's not mandatory, but learning vim will make life much easier. I personally recommend this [guide](https://github.com/iggredible/Learn-Vim?tab=readme-ov-file). You can also learn vim through playing a [video game](https://vim-adventures.com/)

### VS Code (Or any other editor that supports openssh, like Cursor)
The easiest tool for editting your code on remote server. 

For Torch HPC, you may need to login with microsoft auth several times. If you find it annoying, please check [https://github.com/wenboluu/Ignition](https://github.com/wenboluu/Ignition) out for a work around.


## Access HPC
### Option1: Connect through terminal
Open terminal app on your mac/windows/linux, and type
```
ssh <netid>@login.torch.hpc.nyu.edu
```
Replace `<netid>` with your own. 

### Option2: Connect through vscode/cursor/...
**Step1:** 
Install Remote-SSH extension. After installation, turn on `Remote.SSH: Show Login Terminal` in vscode/cursor setting.

**Step2:** 
Switch to `Remote Explorer` in left side panel, hover your mouse on the "SSH" tab, and click the "+" sign to add a new ssh connection.
Follow the instruction on UI, and type in `ssh <netid>@login.torch.hpc.nyu.edu`. Replace `<netid>` with your own.

If the `~/.ssh/config` file is automatically opened (e.g. when using cursor), then within that file, append the following lines:

```
Host torch
  HostName login.torch.hpc.nyu.edu
  User <netid>
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null
  LogLevel ERROR
```

Replace <netid> here with your own.
Now you should find "torch" under "ssh targets" in the left side panel.

**Step3:**
When connecting to torch, pay attention to the botton pannel. Follow the authentication instructions printed in the terminal.

**Step4:**
Click "Open Folder" on the left panel, and type in your folder. Normally you should type `/scratch/<netid>/`. Replace `<netid>` with your own.

Now you are connected to the scratch folder and have fun coding!


## HPC File System
There are four main directories in HPC:
```
/home/$USER
/scratch/$USER
/archive/$USER
```
You can always check your quota usage by typing `myquota`.
### Home [space50GB/files30K]
This is where you will land when you log in. The quota is really small so you should not store your data here.

### Scratch [space5TB/files1M]
This is where you should store your data. You have a lot of space here, but be aware that the data will be deleted after 60 days if not used. Conda environment for python should be installed in singularity overlays, which is stored in scratch. You will know what it means later.

### Archive [space2.0TB/files20K]
This is where you can archive your large data. Avoid storing large number of small files here.


## Connect to GitHub Using SSH Keys

> Referencing to the github official guide: [Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

**Step1: Generate new SSH Key**

Login to your HPC, and type:

```
ssh-keygen -t ed25519 -C "your_email@example.com"
```

(Replace "your_email@example.com" with your own github account email)

Then, You will be prompted:
```
> Enter a file in which to save the key ($HOME/.ssh/id_ed25519):
```

Press `Enter` to use the default key path of `$HOME/.ssh/id_ed25519`, or you can type your own desired path.

Now if you go to folder `~/.ssh`, you may find files `id_ed25519` and `id_ed25519.pub`, which are your generated ssh keypair.



**Step2: Add Private SSH Key in HPC** 

First, start a ssh-agent

```
eval "$(ssh-agent -s)"
```

Second, add your ssh key

```
ssh-add ~/.ssh/id_ed25519
```

In our case, the ssh key is the default `~/.ssh/id_ed25519`, if you didn't use the default path at **step1**, then replace it with your own desired path.



**Step3: Add Public SSH Key to your GitHub**

We assume that you've already got a github account.

First, print out your public ssh key using:

```
cat ~/.ssh/id_ed25519.pub
```

Copy the content in `~/.ssh/id_ed25519.pub`

Then, login to Github -> Click your profile on the top right corner -> Go to **Settings** -> Click on **SSH and GPG keys** on the left side bar.

Now click the **<span style="color: blue">New SSH Key</span>** button, paste your public ssh key into **Key** section, and type whatever you like in **Title** section.

Finally, check the permission to Read/write if applicable.

:tada: Congratulations! You have logged in to GitHub on Greene HPC!


***
**Now that you're on board! <br>
Move on to the [[Quick Start|Lazy Launcher]] guide to get your python code running. <br>
Or check the [[Manual Setup|Manual Setup]] guide to set up your own conda and singularity environment.**
