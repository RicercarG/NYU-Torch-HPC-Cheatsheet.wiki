If you are not interested in how HPC operates, and just want to set up a python environment to run your code, then use the following steps to get started.
# Interactive Sessions

Interactive session allows you to run your python code in the terminal just like you do on your local machine. This is **ideal for testing your code and debugging**. However the session will be terminated if you close the terminal or vscode. 

## First Time Setup
### Step1: Log in to torch in terminal/vscode
Remember to connect to NYU VPN/Wifi. Replace `<netid>` with your own.
```
ssh <netid>@login.torch.hpc.nyu.edu
```

### Step2: Clone this cheatsheet repository, and grant execution permission to the script
The following lines clones the lazy launcher code into your `/scratch/$USER/NYU-Torch-HPC-Cheatsheet` folder.
```
cd /scratch/$USER
git clone https://github.com/RicercarG/NYU-Torch-HPC-Cheatsheet.git
cd NYU-Torch-HPC-Cheatsheet
chmod +rx run_setup.sh
```
Run the script for setting up
```
./run_setup.sh
```

You will need to type in your project account. If you don't know, check [projects.hpc.nyu.edu](projects.hpc.nyu.edu), or ask your hpc sponser. It should be something like pr_torch_xxxxxx.

You can reconfigure it later by running `./run_setup.sh` again.

### Step4: Request an interactive CPU/GPU session
It's always a good practice to request for a CPU/GPU node before running any code, using:
```
./chsdevice.sh
```
or using the alias shortcut
```
cdv
```
You can use `cdv` wherever directory you are in.

(fun fact: chs stands for cheatsheet. Typing the full name is too tiring.)

>**What runtime configuration shall I use?**
> - `CPU number`: In most cases, having 1 or 2 is sufficient.
> - `GPU number`: Should be based on your project. If you don't know GPU parallel computing, then require for 1, or 0 for no GPU.
> - `GPU Type`: A100 40GB is the fastest but you have to wait for a long time to get allocated; V100 32GB is in the middle, RTX8000 48GB is the slowest, but easy to get access.
> - `Memory (GB)`: This is the memory for CPUs. 64 works in most cases.
> - `Time (hours)`: This is the maximum time you can use the CPU/GPU node. I recommend 4 or 6 hours.


### Step5: Setup the singularity environment with conda
You can consider `singularity` as a container that wraps up all small programs in python libraries into one large file. In this way, you won't be bothered with errors cause by exceeding quota of file number. <br>
Good news is that you don't have to setup singularity with conda installed from scratch any more. <br>
Download the shell script for setting and launching singularity.

Run the script to setup singularity and conda.
```
./chslauncher.sh
```
or using the alias shortcut
```
clc
```

You can also use `clc` wherever directory you are in.


>**What do these prompted options mean during installation?**
> - `Name Your Singularity Folder`: Since you can have multiple singularity environments, you should give a unique name to your singularity folder. **You will use this name to activate your singularity environment.** It's a good practice to set up a new singularity environment for each project.
> - `cuda version`: This should be based on your project. You can choose from:
>   - **Prebuilt options (Recommended for most cases)**: cuda 11.3, 11.6, 11.8, 12.1
>   - **Custom CUDA version**: Build any CUDA version from Docker Hub (e.g., 12.4, 12.5, etc.)
>     - The script will automatically try multiple minor versions to find the best available Docker tag
>     - Useful for projects requiring specific CUDA versions not in the prebuilt list
>     - Takes longer to build but provides maximum flexibility
> - `Size of overlay`: This decides how large and how many python libraries you can install. For LLM or Diffusers projects, I empirically recommand `overlay-50G-10M`.
> - `Open on demand jupyter notebook?`: The way of running jupyter notebook on hpc is using `open on demand`. Some operations need to be done to enable your conda environment to be recognized by notebook. Type 'y' to let the script do the work for you.


### Step6: Activate the singularity and conda environment
Run the sample script again, and type in your singularity folder name that you created in the previous step.
```
clc
```

>**What's the difference between Read and Write mode?**
> - `Read and Write`: You can add files into the singularity. This is useful when you are setting up your conda environment. However, one singularity overlay can only be written by one process at a time. 
> - `Read only`: You can only read the files in the singularity environment. This is useful when you want to use a pre-built singularity environment.

If you see your terminal prompt changes to `singularity:~$`, then you are successfully activated the singularity environment.

### Step7: Double check the conda environment, and start coding
When this script is finished, you will see a new folder in your scratch directory named as your singularity folder name. That's where everything used for running python is stored.

Now you can activate conda by typing
```
source /ext3/env.sh
```
or using the alias shortcut
```
se
```

And then, Check your conda path by
```
which conda
```
- If you see `/ext3/miniconda3/bin/conda`, then you are good to go. <br>

- If you get message like `Illegal option --` `Usage: /usr/bin/which [-a] args`, Don' panic, run `unset -f which`, then type `which conda` again. <br>

- **If you can't see anything after typing `which conda`, check [[ this part of troubleshooting|Trouble Shooting#conda-environment-installation-failed ]] for help.**

You can also check python and pip using `which python` and `which pip`. Their path should be `/ext3/miniconda3/bin/python` and `/ext3/miniconda3/bin/pip` respectively. <br>

Now you are all set. Install your python libaries, and run python using `python file.py`, just like you do in the terminal on your local machine. <br>Note that vscode python debugger won't work in HPC, so you have to test the code in vscode integrated terminal.

> If you want to quit the singularity, or meet any other problems, check the [[trouble shooting|Trouble Shooting]] guide.

## Afterwards
The next time you login to HPC after setting up, all you need to do are:

**Step 1** 

Change to your scratch directory:

```
cd /scratch/<netid>
```

**Step 2** 

Request a CPU/GPU node:

`cdv` or `chsdevice.sh`

**Step 3** 

Activate/Create the singularity environment:

`clc` or `chslauncher.sh`

**Step 4** 

Activate conda inside singularity (and also [activate/create your conda environment](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) if necessary):

`se` or `source /ext3/env.sh`

Then you can start testing your python scripts. Just that easy. 

>**Note for Custom CUDA builds**: If you built from a custom CUDA version and find that basic packages like `wget`, `curl`, `git`, `nano` are missing, you can install them using conda: `conda install -c conda-forge wget curl git nano`

>Tips: If you are new to using conda on linux, you can google or prompt chatgpt with `How to create conda environment on linux?` for help.



# SLURM Batch Jobs

SLURM is a job scheduler that allows you to run your code in the background, and will keep running even if you close the terminal or vscode. This is **ideal for running large-scale experiments that take a long time to finish**. However the session will be terminated if your code has bugs, so make sure to test your code in interactive sessions first.

### Step0: Have Your Singularity Environment Setup
Same as all above, you should have your singularity environment ready before submitting a batch job. 

### Step1: Open the template and modify it
A sbatch template I wrote is located in `NYU-Torch-HPC-Cheatsheet/sbatch_template.slurm`

Copy it to your project folder, and change the following:

[1] Replace `YourEXT3PATH.ext3` with the path to your singularity overlay.

[2] Replace `YourSIFPATH.sif` with the path to your singularity image.
>These two paths will be printed when you activate singulairty environment using launcher script of this cheatsheet: `clc` or `chslauncher.sh`

>After entering your singularity folder name, you will see paths to your overlay and singularity printed in green color. Paste them into the template accordingly.

[3] Replace `REPLACE THIS WITH YOUR COMMANDS` with your actual python commands. All commands should be the same as you type in terminal in an interactive session.

>For example, if you want to run `mycode.py`, then replace it with `python mycode.py`.

### Step3: Submit the job, and wait for it to finish
To submit the job, run the command like below:
```
sbatch sbatch_template.slurm
```
After you submit the job, you can check the status of your job by
```
squeue -u $USER
```
Anything printed in your code will be written to `slurm-******.out`


# Open On Demand Jupyter Notebook 
### Step0: Make your singularity environment compatible with jupyter notebook
You need to create a python environment that can be recognized by the notebook. Everything is the same as [[setting up/opening singularity environment for interactive sessions|Lazy Launcher#afterwards]]. 

The only thing you should notice that type 'y' if prompted `Do you want to use this python environment in open on demand jupyter notebook?` when setting up a new singularity, or select `setup this environment for jupyter notebook in OOD` when launching existing singularity environment. 

This should only be done once for each singularity.

### Step1: Install python packages you need for your notebook
With the singularity environment activated, activate conda using

`se` or `source /ext3/env.sh`
Then activate conda base environment before installing packages
```
conda activate base
```
You might find this redundant. However, empirically, if you don't, your package will not be recognized in jupyter notebook. (I'm not sure why this happens). 

Also never use `!pip install` in jupyter notebook, as it will install packages in your home directory rather than in singularity, which will exceed your quota. 


### Step2: Go to Open On Demand in your browser
To run jupyter notebook on HPC, you have to use [open on demand](https://ood.torch.hpc.nyu.edu/), and start an interactive juptyer notebook session.

The [official OOD guide](https://services.rt.nyu.edu/docs/hpc/ood/ood_intro/) has a nice illustration on how to use the gui. 

You don't need to be bothered with steps for setting up singularity and conda environment in the offical guide, since we've already done that in Step0.