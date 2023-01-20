# SLURM `sbatch` Utility
This document provides a description on how to utilize the `sbatch` tool on Lonestar6 as an 
alternative to `idev`. 

## Quick Reference
This section details SLURM commands and a description of the SLURM script for quick
referencing. Later sections provide guided examples and detailed explanations. 

### Commands
* `sbatch <script.sh>`: Adds a formatted SLURM script to the queue it specifies.
* `squeue -u <username>`: Lists the different jobs a specific user has running, along with
each job's name, ID, partition (queue), time, node count, and status (PD=pending, R=running).
* `scancel <job id>`: Cancels a specific job. Use `squeue` to find its ID.

### SLURM Script
Scripts are typed in regular bash, but with special comments at the beginning. Special 
SLURM comments must come before any commands. An example SLURM script is provided:
```
#!/bin/bash
# Script name: "driver.sh"

#SBATCH -p normal    # Partition (queue) to enter 
#SBATCH -t 24:00:00  # Max time to run for, format is hh:mm:ss
#SBATCH -N 1         # Number of nodes
#SBATCH -n 1         # Number of tasks 

# Include to receive an email update when the queue accepts/finishes your script
#SBATCH --mail-type=all
#SBATCH --mail-user=email@address.com

# Commands go after all #SBATCH comments 
date
cd $WORK/my-project
module load tacc-singularity
singularity exec --cleanenv my-image.sif ./my-singularity-script.sh
```

While not necessary, in the case of projects involving input through Singularity, a second 
script must be provided (note that the final line of the above SLURM script references the 
below one):
```
#!/bin/bash
# Script name: my-singularity-script.sh

source ~/.bashrc
echo "Hello, world!"
```

To add this example to Lonestar6's queue: 
```
sbatch driver.sh
```

## Introduction
While `idev` is useful for preparing a workload or understanding a process, it should be 
avoided when possible due to it requiring constant activity. If Lonestar6 
detects the node is idle or the user is otherwise not actively viewing the session, then the
session will end early. This is a problem in two circumstances: 

1. After waiting for a node to start. If the user decides they require a
long interactive session (e.g., 12-48 hours) it may take several hours for the session to begin.
2. After a session abruptly ended with an error or due to the session timing out. The user may
unknowingly believe the session is continuing to run as planned, or the user may be away from
their computer and incapable of recovering quick enough before the node automatically closes
early.

While the interactivity of `idev` sessions is nice, it is not always required for many programs.
This document describes how you can (1) automate all commands on a node with a script and (2) 
get updates on the node's progress. 

## Preparation 
To begin, it's important to understand what commands should go into the script. Start by
running an interactive session like normal, but on the reduced subset of nodes for a short time
period: 

```
idev -p vm-small -m 20
```

Due to the production queue being `vm-small` and the time being a short 20 minutes, this should
take only moments for the server to allocate. The goal at this point is to understand what 
commands should be run during the *real* long-running session. Now, run through the commands 
you want to execute and copy each command into an external document (e.g., a desk notepad).

If our goal is for the node to go to a directory, run a script, shell into a singularity
image, and execute another script, then the program input from login to idev may look like: 

```
login1.ls6(1)$ idev -p vm-small -m 20
 -> job status:  PD
 -> job status:  R
v320-006.ls6(2)$ cd $WORK/my-project
v320-006.ls6(3)$ ./my-main-script.sh
v320-006.ls6(4)$ module load tacc-singularity 
v320-006.ls6(5)$ singularity shell --cleanenv my-image.sif 
Singularity> ./sub-script.sh
```

The project may be more complicated this, with more steps or longer scripts, but the
objective in this steps is to ensure that the normal node will run successfully without user
interaction. It may be useful to replace certain scripts or files with stubs or to inject
`exit` commands into bash scripts. 

## Automation 
Now that the commands are written and tested to ensure they can be automated, we can create
the SLURM script that will kick them off. These scripts will be provided to the queue
scheduler which will handle executing it sometime afterwards when resources are available. 
The format of the scripts require special comments to be placed at the top before any
commands which standardizes the passing of arguments to the command. The commands are
run just as if the user typed them themself.

Continuing our example from earlier, we can assume the scripts we wanted to run were very
time consuming and would take an entire 48 hours to finish. Additionally, we can assume that 
it consists only of sequential operations. Our SLURM script may look like: 
```
#!/bin/bash
# Script name: "my-driver-script.sh"

#SBATCH -p normal    # Partition (queue) to enter
#SBATCH -t 48:00:00  # Max time to run for, format is hh:mm:ss
#SBATCH -N 1         # Number of nodes
#SBATCH -n 1         # Number of tasks 

# Include to receive an email update when the queue accepts/finishes your script
#SBATCH --mail-type=all
#SBATCH --mail-user=email@address.com

# Commands go after all #SBATCH comments 
date   # Not required, but sometimes helpful 
cd $WORK/my-project
./my-main-script.sh

# If Singularity is used, you should exec instead of shell. The exec'd script is
# shown next
module load tacc-singularity
singularity exec --cleanenv my-image.sif ./my-singularity-script.sh
```

Note: if `singularity shell` is used originally, it should be changed to `singularity exec` 
along with a script. This is because `shell` involves user interaction, which will not 
be provided in this automated state. For our program, we involve a new script that is run 
explicitly inside of Singularity: 
```
#!/bin/bash
# Script name: "my-singularity-script.sh"
source ~/.bashrc
./sub-script.sh
```

## Execution and Monitoring
At this point, we have a SLURM script which contains a list of commands a node can execute
and (optionally) a separate Singularity script that will run within a Singularity container.
We can start off the SLURM script from our example by executing: 
```
sbatch my-driver-script.sh
```

Due to the large time requirement our script specified, this may take a significant amount 
of time to begin. If the `#SBATCH --mail` flags were given, then an email should be sent to
the provided address once the script started. To monitor the script and see its progress, we
can use the command:
```
squeue -u <username>
```
Replacing <username> with your own Lonestar6 username. This shows the name of each job you 
have running, along with its status (where PD=pending and R=running), how long its been 
running for, and its ID. To cancel a task, identify its ID and run: 
```
scancel <id>
```

Finally, the output of the script is put into a file in your home directory named 
`slurm-<job id>.out`. The file is created once the job begins, and updates each time your 
script produces any output. 

Note: if you want to test the script again to make sure it works before waiting 
for the real program to run, simply edit the script and change the `#SBATCH -t` flag to a
smaller time, and the `#SBATCH -p` flag to `vm-small`. Then, view the `slurm-00000.out' file
to see if the correct output was yielded. 