# Bash Alias (shortcuts)
You can create shortcuts for frequently used commands.
If you set up with lazy launcher, then some basic aliases have already been created.

1. Open the bash profile `.bashrc` with your favorite text editor. The file is located in your home directory.
    For example, you can open it with `vim` by typing:
    ```
    vim ~/.bashrc
    ```

2. Add custom aliases at the end of the file. You can check [Hammond's guide](https://abstracted-crime-34a.notion.site/63aae4cc39904d11a5c744f480a42017?v=261a410e1fe24d0294ed744c21a41015&p=9e060b23365648f9bc6533007743e941&pm=s) or ask ChatGPT for more. Here are some examples:
    ```
    # for modifying bashrc with vim
    alias vrc='vim ~/.bashrc'
    alias src='source ~/.bashrc'

    # utils
    alias se='source /ext3/env.sh'
    alias sq='squeue -u $USER'
    alias sc='cd /scratch/$USER'

    # for checking folder size and file number
    alias lsdu='du -d 1 . -h'
    alias lsfn='for d in $(find $(pwd) -maxdepth 1 -mindepth 1 -type d | sort -u); do n_files=$(find $d | wc -l); echo $d $n_files; done'

    # add shortcut for opening cheatsheet scripts
    alias cdv='/scratch/$USER/NYU-Torch-HPC-Cheatsheet/chsdevice.sh'
    alias clc='/scratch/$USER/NYU-Torch-HPC-Cheatsheet/chslauncher.sh'
    ```
3. After saving the file, you need to source the bashrc file to apply the changes by typing:
    ```
    source ~/.bashrc
    ```
    If you added `src` alias above, then the next time you can simply type `src` to apply the changes.



# Some Useful Linux Commands
* delete files by file name recursively
```
rm -rf `find . -type $filetype -name $filename`
```

<!-- # Sharing Your Files with Other HPC Users
In HPC, you can grant access to your files to others by changing the permission settings. Here is how you can do it. (You can also check the [official guide](https://services.rt.nyu.edu/docs/hpc/storage/sharing_data_on_hpc/) for more details.)

## Basic Knowledge with ACL(Access Control List)
* Levels of permission: `r` (read), `w` (write), `x` (execute)
* Three types of users: `u` (user), `g` (group), `o` (others)
* You can check the ACL permission using `getfacl`, for example `getfacl myfile.txt`
* You can set the ACL permission using `setfacl`, 
    * for example `setfacl -m u:netid:rwx myfile.txt`. This command gives the user `netid` read, write, and execute permission to `myfile.txt`. 
    * If you only want to give read permission, you can use `setfacl -m u:netid:r-- myfile.txt`.

## Example Usage
Suppose your netid is `user1` want to share all files in your folder `scratch/user1/project/weights` with netid `user2`, you can do the following:
```bash
setfacl -m u:user2:r-x /scratch/user1
setfacl -m u:user2:r-x /scratch/user1/project
setfacl -Rm u:user2:rwx /scratch/user1/project/weights
```
**Note that you have to give `user2` at least read and execute permission to all parent folders of the target folder.**  -->


# Sending Files Across Devices
You can send files easily between your local machine and HPC.

## Option 1: rsync or rclone
Follow the official instructions for [Data Transfers](https://services.rt.nyu.edu/docs/hpc/storage/data_transfers/)

## Option 2: scp
As an alternative to rsync, scp is good for sending small files.

Suppose you want to send a file from HPC to your local machine, then **in the terminal of your local machine**.

For a single file:
```
scp -p <netid>@dtn.torch.hpc.nyu.edu:/path/to/your/hpc/file /path/to/your/local/directory
```

For a folder, use the recursive flag:
```
scp -rp <netid>@dtn.torch.hpc.nyu.edu:/path/to/your/hpc/folder /path/to/your/local/directory
```



# AWS S3 Connection
If your project workflow involves AWS, for example, you want to use AWS S3 to store your data, you can set up the AWS CLI in HPC. Here is how you can do it.

**Note that only SSO login is covered here**

1. Install the AWS CLI
    Since we don't have sudo permission, we need to install the AWS CLI in our home directory manually.
    Just copy and paste the following commands in your terminal, and you are good to go.
    ```
    curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
    unzip awscliv2.zip
    ./aws/install -i ~/aws-cli -b ~/bin
    export PATH=~/bin:$PATH
    source ~/.bashrc
    ```

2. Configure Profile
    After installing the AWS CLI, you need to configure your profile. You will be prompted to enter your credentials. Ask ChatGPT for help if you are not sure about what to enter.
    - For regular AWS account, you can use the following command:
    ```
    aws configure
    ```

    - For SSO login, you should use:
    ```
    aws configure sso
    ```

3. Check config (optional)
    You can check if your profile is correctly set up.
    ```
    aws configure list-profiles
    ```
    You should see your profile name that you just configured, then type:
    ```
    aws sso login --profile <your-profile-name>
    ```
    (Replace `<your-profile-name>` with your actual profile name)

4. Upload a directory to S3
    After configuring your profile, you can upload a directory to S3 using the following command:
    ```
    aws s3 cp /path/to/your/directory s3://your-bucket-name/ --recursive --profile <your-profile-name>
    ```