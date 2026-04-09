## Using Columbia's HPC

[Ginsburg HPC Cluster User Guide](https://confluence.columbia.edu/confluence/display/rcs/Ginsburg+HPC+Cluster+User+Documentation)

## Registering for Ginsburg account

Please note that you are not automatically part of the Ginsburg HPC. If you want to access Ginsburg, please let Robbie know, and he will be able to cc you and write to the HPC administrator to be allowed access to Ginsburg. 

## Logging In
You will need to use SSH (Secure Shell) to access the cluster.  Windows users can use [PuTTY](http://www.columbia.edu/acis/software/putty/) or [Cygwin](http://www.cygwin.com/). MacOS users can use the built-in Terminal application or [Cyberduck](https://cyberduck.io/).

Users log in to the cluster's submit node, located at [ginsburg.rcs.columbia.edu](http://ginsburg.rcs.columbia.edu/) or use the shorter form [burg.rcs.columbia.edu](http://burg.rcs.columbia.edu/).  If logging in from a command line, type:

    $ ssh <UNI>@ginsburg.rcs.columbia.edu
    
    OR
    
    $ ssh <UNI>@burg.rcs.columbia.edu

Once prompted,  you need to provide your usual Columbia password.

To login with Putty, type in username@burg.rcs.columbia.edu, then provide your password

## SSH Shortcut & Passwordless Login

Step 1 : Create the SSH Shortcut

  1. Open Terminal (Mac) or a bash shell (Windows).
  2. Open (or create) your SSH config file:
  nano ~/.ssh/config
  3. Add the following block, replacing abc1234 with your UNI:
  Host ginsburg
      HostName burg.rcs.columbia.edu
      User abc1234
  4. Save and exit: press Ctrl+X, then Y, then Enter.
  5. Test it:
  ssh ginsburg
  5. You should be prompted for your password as usual — but no
  more typing the full address.

Step 2 : Remove the Password Prompt (SSH Key)

  1. Generate an SSH key on your local machine (skip if you already have one):
  ssh-keygen -t ed25519
  1. Press Enter at every prompt to accept the defaults. This creates ~/.ssh/id_ed25519.pub on your computer.
  2. Copy your public key — display it in your terminal and select/copy the entire output:
  cat ~/.ssh/id_ed25519.pub
  2. It will look something like:
  ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA...
  abc1234@your-computer
  3. Log into Ginsburg with your password (last time you'll need to):
  ssh ginsburg
  4. Once connected, run these commands to paste your key into the right place:
  mkdir -p ~/.ssh
  nano ~/.ssh/authorized_keys
  5. Paste your key (the line you copied in step 2) on a new line, then save: Ctrl+X, Y, Enter.
  6. Set the correct permissions (required — SSH will ignore the key otherwise):
  chmod 700 ~/.ssh
  chmod 600 ~/.ssh/authorized_keys
  7. Exit and test:
  exit
  ssh ginsburg
  8. You should now be logged in without a password.

## VS Code Remote Development

Instead of editing files through the terminal, you can use Visual Studio Code to browse folders, open files, and edit code on Ginsburg just like it were on your own computer.

Step 0 : Requirements

- Visual Studio Code installed on your computer
- Your SSH shortcut set up (see previous section — ssh ginsburg must work)

Step 1 : Install the extension

1. Open VS Code.
2. Click the Extensions icon in the left sidebar (or press Ctrl+Shift+X / Cmd+Shift+X).
3. Search for Remote - SSH and Remote Explorer and install them .

Step 2 : Connect to Ginsburg

1. In VS Code, open the Remote Explorer panel from the left sidebar (it looks like a monitor icon).
2. Under Remotes (Tunnels/SSH), you should see ginsburg listed — this comes from your SSH config file set up earlier.
3. Click the arrow icon next to ginsburg to connect.
4. A new VS Code window will open. The first time, it will install a small helper on Ginsburg — this takes about a minute.
5. Once connected, the bottom-left corner of VS Code will show

Step 3 : Open Your Project Folder

1. In the connected window, go to File → Open Folder
2. Navigate to your project directory on Ginsburg (e.g.,/burg/home/abc1234/your-project/).
3. Click OK.

You can now browse files in the sidebar, open and edit scripts, and use the built-in terminal (Ctrl+backtick) — all running directly on Ginsburg.

## Submit Account
You must specify your account whenever you submit a job to the cluster. 

ehsmsph | Environmental Health Sciences Mailman School of Public Health
-- | --

*It is important to switch from the login node (original node you log into) and the ehs node, where you will run jobs
This code will switch to the ehs node, and open a 2 hour session
srun --pty -t 0-2:00 -A ehsmsph /bin/bash

*If you will use R, make sure you install R in the cluster environment if not already installed
To see available versions: module avail R
To install R: module load R/4.4.2
To confirm: R --version

##Linking your github to the cluster environment
*There are likely multiple ways to do this, this is what Wil did*
1. Generate SSH key on cluster
ssh-keygen -t rsa -b 4096 -C "your_email@cumc.columbia.edu"

When prompted:
"Enter file in which to save the key" — just press Enter to accept the default:
~/.ssh/id_rsa
You can optionally enter a passphrase (recommended for security) or leave it blank.
You should now have:
~/.ssh/id_rsa → your private key (never share)
~/.ssh/id_rsa.pub → your public key (safe to share)

2. Add your public key to Github
Copy public key:
cat ~/.ssh/id_rsa.pub

Then:
Go to: https://github.com/settings/keys
Click "New SSH key"
Title: something meaningful like Cluster SSH Key
Key: paste the full output from the cat command
Click "Add SSH key"

3. Test the connection
Verify GitHub recognizes your key:
ssh -T git@github.com

If it works, you’ll see:
Hi your-username! You've successfully authenticated...

4. Configure Git
git config --global user.name "Your Full Name"
git config --global user.email "your_email@institution.edu"

5. Use github!
Clone repos using the SSH URL:
git clone git@github.com:your-username/your-repo.git

From the cluster you can now push:
git add .
git commit -m "Update results"
git push origin main

and pull:
git pull origin main

6. In R, if not already done, set up the git connection and clone the repo
1. Copy the SSH URL from GitHub
Go to your GitHub repo (e.g., https://github.com/sparklabnyc/resources)
Click "Code" → Choose SSH tab → Copy this:
git@github.com:sparklabnyc/resources.git

2.In RStudio: Clone the Repo
File → New Project → Version Control → Git

Repository URL: paste the SSH link (git@github.com:...)
Project Directory Name: e.g., resources
Create Project As Subdirectory Of: e.g., ~/Documents/code/
Click Create Project.

RStudio will:
Clone the GitHub repo
Create a new .Rproj file
Set up Git tab in the RStudio toolbar

*Now you should be able to make commits push locally in R onto git, which can then be pulled onto the cluster

## Submit Shell Scripts
The script will run the R script. The output will be written to a file in your current directory.

    #!/bin/bash
    # name_of_the_shellscript.sh
    # Slurm script to run R program

    #SBATCH -A ehsmsph               # Replace ACCOUNT with your group account name
    #SBATCH -J                       # The job name
    #SBATCH -p serial_requeue        # Partition to submit to
    #SBATCH -c 4                     # The number of CPU cores to use. Max 32.
    #SBATCH -t 2-12:30               # Runtime in D-HH:MM
    #SBATCH --mem-per-cpu=12G        # The memory the job will use per CPU core

    module load R/4.3.1

    # create output dir
    OUTPUT_DIR="/burg/home/path/to/your/project"

    # Command to execute R code using srun
    srun Rscript name_of_Rscript.R > ${OUTPUT_DIR}/routput_${TIMESTAMP} 2>&1

#Further example script from Wil
-you need to use the 'nano' command in linux to edit text and create an .sh script, recommend typing out and creating in R first
-this .sh script is created in nano, and it runs the Rscript "tthm_ginsburg_Step1.R"; so this R script needs to exist on your cluster environment
For me I pulled it from github 

#!/bin/bash
  
#SBATCH -A ehsmsph         
#SBATCH --job-name=tthm_step1
#SBATCH -N 1
#SBATCH -c 8
#SBATCH --time=8:00:00              
#SBATCH --mem=256G
#SBATCH --output=tthm_step1_%j.out
#SBATCH --error=tthm_step1_%j.err

# Load R module
module load R/4.4.2

# Navigate to the Git project folder
cd ~/CWSDBP/CWSDBP_git

# Run the R script
Rscript tthm_ginsburg_Step1.R

## Job Submission
If this script is saved as helloworld.sh you can submit it to the cluster with:

    $ sbatch helloworld.sh

This job will create one output file name slurm-####.out, where the #'s will be replaced by the job ID assigned by Slurm. If all goes well the file will contain the words "Hello World" and the current date and time.

See the [Slurm Quick Start Guide](http://slurm.schedmd.com/quickstart.html) for a more in-depth introduction on using the Slurm scheduler.

#In the Wil example
sbatch run_tthm_step1.sh
in the cluster runs the job
squeue -u $USER
to see if the job is still running

## Tips in operating the Slrum
### [Installing R Packages on Ginsburg](https://confluence.columbia.edu/confluence/display/rcs/Ginsburg+-+Job+Examples#GinsburgJobExamples-InstallingRPackagesonGinsburg)

### Job Arrays
Multiple copies of a job can be submitted by using a job array. The --array option can be used to specify the job indexes Slurm should apply.


--array=<indexes> | -a <indexes> | Submit a job array. | #SBATCH -a 1-4 | See below for discussion of job arrays.
-- | -- | -- | -- | --


real example in the shell script file 

    #SBATCH --array=1-100 
    #SBATCH --ntasks=20 # How many jobs to run at the same time and the total number of jobs

    # Extract the array index
    array_index=$SLURM_ARRAY_TASK_ID

We can also modify the desired index based on the setting array index, e.g.,
    
    desired_index=$((array_index + 1000))

Command to execute R code using srun

    srun Rscript /burg/home/name_of_Rscript.R $desired_index >> ${OUTPUT_DIR}/routput${desired_index} 2>&1

Or

    Rscript --vanilla name_of_Rscript.R ${SLURM_ARRAY_TASK_ID} > routput${SLURM_ARRAY_TASK_ID} 2>&1

After making this change, in your R script, you should use:

```R
args <- commandArgs(trailingOnly=TRUE)
index <- as.numeric(args[1])  # retrieve the 1st argument
```
You can also print the args to the standard output to double check

```R
cat("Arguments received:", args, "\n")
```

### Extract the failed tasks into an array
Sometimes we might face failed or incomplete tasks for certain arrays due to memory or computational competency, we can apply the code below to retrieve the failed tasks into an array

    # Step 1: Extract the failed tasks into an array
    FAILED_TASKS=($(sacct -j job_id --format=JobID,State | grep FAILED | awk 'NR % 3 == 1' | awk -F'[_]' '{print $2}' | awk '{print $1}'))
    
    # Step 2: Convert the array to a comma-separated string
    FAILED_TASKS_STR=$(IFS=,; echo "${FAILED_TASKS[*]}")

    #SBATCH --array=${FAILED_TASKS_STR}