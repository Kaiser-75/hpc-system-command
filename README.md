# Linux / HPC Cluster Command Cheat Sheet

A practical command reference for working on Linux GPU clusters: **SSH → shell → files → environments → GPU allocation → run code → monitor jobs → copy data/results → troubleshoot**.



## Table of Contents

- [1. Typical Cluster Workflow](#1-typical-cluster-workflow)
- [2. SSH Into a Cluster](#2-ssh-into-a-cluster)
- [3. SSH Configuration](#3-ssh-configuration)
- [4. SSH Keys](#4-ssh-keys)
- [5. Basic Linux Navigation](#5-basic-linux-navigation)
- [6. Files and Directories](#6-files-and-directories)
- [7. Viewing and Editing Files](#7-viewing-and-editing-files)
- [8. Search Commands](#8-search-commands)
- [9. Disk Usage and Storage](#9-disk-usage-and-storage)
- [10. Permissions and Ownership](#10-permissions-and-ownership)
- [11. Archives and Compression](#11-archives-and-compression)
- [12. Persistent Shells: tmux and screen](#12-persistent-shells-tmux-and-screen)
- [13. Environment Modules](#13-environment-modules)
- [14. Python Environments](#14-python-environments)
- [15. GPU Inspection](#15-gpu-inspection)
- [16. Slurm Basics](#16-slurm-basics)
- [17. Interactive CPU Allocation](#17-interactive-cpu-allocation)
- [18. Interactive GPU Allocation](#18-interactive-gpu-allocation)
- [19. Running Commands with srun](#19-running-commands-with-srun)
- [20. Batch GPU Jobs with sbatch](#20-batch-gpu-jobs-with-sbatch)
- [21. Multi-GPU Jobs](#21-multi-gpu-jobs)
- [22. Multi-Node Jobs](#22-multi-node-jobs)
- [23. Job Monitoring](#23-job-monitoring)
- [24. Canceling Jobs](#24-canceling-jobs)
- [25. Slurm Job Information](#25-slurm-job-information)
- [26. Running Python Code](#26-running-python-code)
- [27. Running Long Processes](#27-running-long-processes)
- [28. Environment Variables](#28-environment-variables)
- [29. Git on a Cluster](#29-git-on-a-cluster)
- [30. SCP File Transfer](#30-scp-file-transfer)
- [31. rsync File Transfer](#31-rsync-file-transfer)
- [32. SFTP](#32-sftp)
- [33. Copying Through a Jump Host](#33-copying-through-a-jump-host)
- [34. SSH Port Forwarding](#34-ssh-port-forwarding)
- [35. Jupyter on a GPU Node](#35-jupyter-on-a-gpu-node)
- [36. Process Monitoring](#36-process-monitoring)
- [37. CPU and Memory Monitoring](#37-cpu-and-memory-monitoring)
- [38. Killing Processes](#38-killing-processes)
- [39. Bash Redirection and Pipes](#39-bash-redirection-and-pipes)
- [40. Background Jobs](#40-background-jobs)
- [41. Bash History and Shortcuts](#41-bash-history-and-shortcuts)
- [42. Useful Shell Patterns](#42-useful-shell-patterns)
- [43. Data Download Commands](#43-data-download-commands)
- [44. Checksums](#44-checksums)
- [45. Common Slurm Problems](#45-common-slurm-problems)
- [46. Common SSH Problems](#46-common-ssh-problems)
- [47. Common CUDA / GPU Problems](#47-common-cuda--gpu-problems)
- [48. Recommended Project Layout](#48-recommended-project-layout)
- [49. End-to-End Example](#49-end-to-end-example)
- [50. Minimal Daily Cheat Sheet](#50-minimal-daily-cheat-sheet)

---

# 1. Typical Cluster Workflow

A normal session often looks like this:

```bash
# 1. Connect
ssh username@cluster.example.edu

# 2. Go to project
cd ~/projects/my_project

# 3. Start persistent terminal
tmux new -s work

# 4. Load software
module load cuda
module load python

# 5. Activate environment
conda activate myenv

# 6. Request a GPU
srun --partition=gpu --gres=gpu:1 --mem=32G --cpus-per-task=8 --time=04:00:00 --pty bash

# 7. Confirm GPU
nvidia-smi

# 8. Run code
python train.py

# 9. Monitor
nvidia-smi
htop

# 10. Exit compute allocation when finished
exit

# 11. Copy results back to local machine
scp -r username@cluster.example.edu:~/projects/my_project/results ./results
```

---

# 2. SSH Into a Cluster

Basic SSH:

```bash
ssh username@hostname
```

Example:

```bash
ssh khamid@login.cluster.edu
```

Specify port:

```bash
ssh -p 2222 username@hostname
```

Verbose debugging:

```bash
ssh -v username@hostname
```

More verbose:

```bash
ssh -vvv username@hostname
```

Run one remote command without opening an interactive shell:

```bash
ssh username@hostname "hostname"
```

```bash
ssh username@hostname "nvidia-smi"
```

```bash
ssh username@hostname "cd ~/project && git status"
```

Exit SSH:

```bash
exit
```

or:

```text
Ctrl+D
```

---

# 3. SSH Configuration

Create/edit:

```bash
nano ~/.ssh/config
```

Example:

```sshconfig
Host mycluster
    HostName login.cluster.edu
    User username
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60
    ServerAliveCountMax 5
```

Then connect with:

```bash
ssh mycluster
```

Copy using alias:

```bash
scp file.txt mycluster:~/project/
```

Useful option:

```sshconfig
Host mycluster
    HostName login.cluster.edu
    User username
    ForwardAgent yes
```

Use `ForwardAgent` only when needed and when you trust the remote system.

---

# 4. SSH Keys

Generate an Ed25519 key:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Default files:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

Copy public key to server:

```bash
ssh-copy-id username@hostname
```

If `ssh-copy-id` is unavailable:

```bash
cat ~/.ssh/id_ed25519.pub
```

Then append it remotely to:

```text
~/.ssh/authorized_keys
```

Correct SSH permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/config
```

Start SSH agent:

```bash
eval "$(ssh-agent -s)"
```

Add key:

```bash
ssh-add ~/.ssh/id_ed25519
```

List loaded keys:

```bash
ssh-add -l
```

---

# 5. Basic Linux Navigation

Show current directory:

```bash
pwd
```

List files:

```bash
ls
```

Detailed listing:

```bash
ls -l
```

Include hidden files:

```bash
ls -la
```

Human-readable sizes:

```bash
ls -lh
```

Change directory:

```bash
cd project
```

Home:

```bash
cd ~
```

Parent:

```bash
cd ..
```

Previous directory:

```bash
cd -
```

Root:

```bash
cd /
```

---

# 6. Files and Directories

Create directory:

```bash
mkdir results
```

Create nested directories:

```bash
mkdir -p outputs/checkpoints/run1
```

Create file:

```bash
touch notes.txt
```

Copy file:

```bash
cp source.txt destination.txt
```

Copy directory:

```bash
cp -r source_dir destination_dir
```

Move/rename:

```bash
mv old.txt new.txt
```

Move directory:

```bash
mv results archive/
```

Remove file:

```bash
rm file.txt
```

Remove directory recursively:

```bash
rm -r directory
```

Force remove:

```bash
rm -rf directory
```

> `rm -rf` is destructive. Double-check the path before pressing Enter.

Safe interactive removal:

```bash
rm -ri directory
```

Create symbolic link:

```bash
ln -s /path/to/target link_name
```

Inspect symbolic link:

```bash
ls -l link_name
```

Resolve absolute target:

```bash
readlink -f link_name
```

---

# 7. Viewing and Editing Files

Print file:

```bash
cat file.txt
```

Scroll through file:

```bash
less file.txt
```

Quit `less`:

```text
q
```

First lines:

```bash
head file.txt
```

First 50 lines:

```bash
head -n 50 file.txt
```

Last lines:

```bash
tail file.txt
```

Follow a growing log:

```bash
tail -f train.log
```

Last 100 lines and follow:

```bash
tail -n 100 -f train.log
```

Editors:

```bash
nano file.py
```

```bash
vim file.py
```

---

# 8. Search Commands

Find file by name:

```bash
find . -name "train.py"
```

Case-insensitive:

```bash
find . -iname "*.jpg"
```

Find directories:

```bash
find . -type d -name "checkpoints"
```

Find files larger than 1 GB:

```bash
find . -type f -size +1G
```

Search text recursively:

```bash
grep -R "learning_rate" .
```

Show line numbers:

```bash
grep -Rn "learning_rate" .
```

Case-insensitive:

```bash
grep -Rni "cuda" .
```

Search Python files only:

```bash
grep -Rn --include="*.py" "DataLoader" .
```

If `ripgrep` is installed:

```bash
rg "learning_rate"
```

Find executable:

```bash
which python
```

```bash
which nvcc
```

Show all command locations:

```bash
type -a python
```

---

# 9. Disk Usage and Storage

Filesystem free space:

```bash
df -h
```

Size of current directory:

```bash
du -sh .
```

Size of subdirectories:

```bash
du -sh *
```

Sort by size:

```bash
du -sh * | sort -h
```

Largest items:

```bash
du -ah . | sort -rh | head -n 30
```

Check inode usage:

```bash
df -i
```

Cluster quota commands vary. Common examples:

```bash
quota -s
```

Lustre systems may support:

```bash
lfs quota -u "$USER" /path/to/filesystem
```

---

# 10. Permissions and Ownership

View permissions:

```bash
ls -l
```

Make script executable:

```bash
chmod +x script.sh
```

Owner read/write/execute only:

```bash
chmod 700 script.sh
```

Typical private file:

```bash
chmod 600 secret.txt
```

Typical readable script:

```bash
chmod 755 script.sh
```

Change permissions recursively:

```bash
chmod -R u+rwX project/
```

Change group:

```bash
chgrp -R research_group project/
```

Set group read/write recursively:

```bash
chmod -R g+rwX project/
```

Set group inheritance on directory:

```bash
chmod g+s shared_directory
```

---

# 11. Archives and Compression

Create `.tar.gz`:

```bash
tar -czf project.tar.gz project/
```

Extract `.tar.gz`:

```bash
tar -xzf project.tar.gz
```

List archive:

```bash
tar -tzf project.tar.gz
```

Create `.tar`:

```bash
tar -cf project.tar project/
```

Extract `.tar`:

```bash
tar -xf project.tar
```

Zip:

```bash
zip -r project.zip project/
```

Unzip:

```bash
unzip project.zip
```

Gzip one file:

```bash
gzip large.txt
```

Decompress:

```bash
gunzip large.txt.gz
```

---

# 12. Persistent Shells: tmux and screen

## tmux

Create session:

```bash
tmux new -s work
```

Detach:

```text
Ctrl+B, then D
```

List sessions:

```bash
tmux ls
```

Reattach:

```bash
tmux attach -t work
```

Kill session:

```bash
tmux kill-session -t work
```

New tmux window:

```text
Ctrl+B, then C
```

Next window:

```text
Ctrl+B, then N
```

Previous window:

```text
Ctrl+B, then P
```

Select window:

```text
Ctrl+B, then number
```

Split vertically:

```text
Ctrl+B, then %
```

Split horizontally:

```text
Ctrl+B, then "
```

Move between panes:

```text
Ctrl+B, then arrow key
```

## screen

Create:

```bash
screen -S work
```

Detach:

```text
Ctrl+A, then D
```

List:

```bash
screen -ls
```

Reconnect:

```bash
screen -r work
```

---

# 13. Environment Modules

Many HPC clusters use Lmod or Environment Modules.

List loaded modules:

```bash
module list
```

Available modules:

```bash
module avail
```

Search:

```bash
module spider cuda
```

Load:

```bash
module load cuda
```

Load specific version:

```bash
module load cuda/12.4
```

Unload:

```bash
module unload cuda
```

Remove all modules:

```bash
module purge
```

Show module details:

```bash
module show cuda
```

Typical setup:

```bash
module purge
module load gcc
module load cuda
module load python
```

---

# 14. Python Environments

## Conda

Check:

```bash
conda --version
```

Create:

```bash
conda create -n myenv python=3.11
```

Activate:

```bash
conda activate myenv
```

Deactivate:

```bash
conda deactivate
```

List environments:

```bash
conda env list
```

Install package:

```bash
conda install numpy
```

Install using pip inside environment:

```bash
python -m pip install torch
```

Export:

```bash
conda env export > environment.yml
```

Create from file:

```bash
conda env create -f environment.yml
```

Remove:

```bash
conda env remove -n myenv
```

## Python venv

Create:

```bash
python -m venv .venv
```

Activate:

```bash
source .venv/bin/activate
```

Deactivate:

```bash
deactivate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Inspect Python:

```bash
which python
python --version
python -m pip --version
```

List installed packages:

```bash
python -m pip list
```

Freeze dependencies:

```bash
python -m pip freeze > requirements.txt
```

---

# 15. GPU Inspection

Show GPUs:

```bash
nvidia-smi
```

Refresh every second:

```bash
watch -n 1 nvidia-smi
```

Compact GPU query:

```bash
nvidia-smi --query-gpu=index,name,memory.total,memory.used,utilization.gpu --format=csv
```

Show CUDA compiler:

```bash
nvcc --version
```

CUDA environment:

```bash
echo "$CUDA_HOME"
echo "$CUDA_VISIBLE_DEVICES"
```

PyTorch GPU test:

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

GPU count:

```bash
python -c "import torch; print(torch.cuda.device_count())"
```

GPU name:

```bash
python -c "import torch; print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'No CUDA GPU')"
```

PyTorch CUDA details:

```bash
python - <<'PY'
import torch
print("Torch:", torch.__version__)
print("CUDA available:", torch.cuda.is_available())
print("Torch CUDA:", torch.version.cuda)
print("GPU count:", torch.cuda.device_count())
for i in range(torch.cuda.device_count()):
    print(i, torch.cuda.get_device_name(i))
PY
```

---

# 16. Slurm Basics

Useful Slurm commands:

| Command | Purpose |
|---|---|
| `sinfo` | Cluster/partition status |
| `squeue` | Job queue |
| `srun` | Run task / interactive allocation |
| `sbatch` | Submit batch script |
| `scancel` | Cancel job |
| `sacct` | Historical job accounting |
| `scontrol` | Detailed job/node information |
| `sprio` | Job priority |
| `sstat` | Live resource usage for running job |

Show partitions:

```bash
sinfo
```

Compact:

```bash
sinfo -s
```

Node-oriented:

```bash
sinfo -N -l
```

Show GPU resources:

```bash
sinfo -o "%P %N %G %C %m"
```

Your jobs:

```bash
squeue -u "$USER"
```

Custom output:

```bash
squeue -u "$USER" -o "%.18i %.10P %.30j %.8T %.10M %.10l %.6D %R"
```

---

# 17. Interactive CPU Allocation

Example:

```bash
srun \
  --partition=compute \
  --cpus-per-task=8 \
  --mem=32G \
  --time=02:00:00 \
  --pty bash
```

Alternative two-step pattern:

```bash
salloc --partition=compute --cpus-per-task=8 --mem=32G --time=02:00:00
```

Then:

```bash
srun --pty bash
```

Check assigned node:

```bash
hostname
```

Exit allocation:

```bash
exit
```

---

# 18. Interactive GPU Allocation

Generic one-GPU request:

```bash
srun \
  --partition=gpu \
  --gres=gpu:1 \
  --cpus-per-task=8 \
  --mem=32G \
  --time=04:00:00 \
  --pty bash
```

Request two GPUs:

```bash
srun \
  --partition=gpu \
  --gres=gpu:2 \
  --cpus-per-task=16 \
  --mem=64G \
  --time=04:00:00 \
  --pty bash
```

Some clusters use:

```bash
--gpus=1
```

or:

```bash
--gpus-per-node=1
```

Specific GPU model, cluster-dependent:

```bash
srun \
  --partition=gpu \
  --gres=gpu:a100:1 \
  --cpus-per-task=8 \
  --mem=64G \
  --time=04:00:00 \
  --pty bash
```

With account:

```bash
srun \
  --account=my_account \
  --partition=gpu \
  --gres=gpu:1 \
  --time=02:00:00 \
  --pty bash
```

With QoS:

```bash
srun \
  --partition=gpu \
  --qos=normal \
  --gres=gpu:1 \
  --time=02:00:00 \
  --pty bash
```

After allocation:

```bash
hostname
nvidia-smi
echo "$CUDA_VISIBLE_DEVICES"
```

> Do not run GPU-heavy code directly on the login node unless your cluster explicitly allows it.

---

# 19. Running Commands with srun

Run a Python script:

```bash
srun python train.py
```

Request resources and execute directly:

```bash
srun \
  --partition=gpu \
  --gres=gpu:1 \
  --cpus-per-task=8 \
  --mem=32G \
  --time=02:00:00 \
  python train.py
```

Unbuffered Python logs:

```bash
srun python -u train.py
```

Run bash command:

```bash
srun bash -c 'hostname && nvidia-smi && python train.py'
```

---

# 20. Batch GPU Jobs with sbatch

Create:

```bash
nano train.slurm
```

Example:

```bash
#!/bin/bash
#SBATCH --job-name=train_model
#SBATCH --partition=gpu
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=12:00:00
#SBATCH --output=logs/%x-%j.out
#SBATCH --error=logs/%x-%j.err

set -euo pipefail

echo "Job ID: $SLURM_JOB_ID"
echo "Node: $(hostname)"
echo "Start: $(date)"

mkdir -p logs

module purge
module load cuda

source ~/miniconda3/etc/profile.d/conda.sh
conda activate myenv

nvidia-smi

python -u train.py

echo "End: $(date)"
```

Create log directory **before submission** when your output path points into it:

```bash
mkdir -p logs
```

Submit:

```bash
sbatch train.slurm
```

Typical output:

```text
Submitted batch job 123456
```

Check:

```bash
squeue -j 123456
```

Read log:

```bash
tail -f logs/train_model-123456.out
```

---

# 21. Multi-GPU Jobs

## Single node, multiple GPUs

Slurm example:

```bash
#!/bin/bash
#SBATCH --job-name=multi_gpu
#SBATCH --partition=gpu
#SBATCH --nodes=1
#SBATCH --gres=gpu:4
#SBATCH --ntasks-per-node=4
#SBATCH --cpus-per-task=8
#SBATCH --mem=128G
#SBATCH --time=12:00:00
#SBATCH --output=logs/%x-%j.out

module purge
module load cuda

source ~/miniconda3/etc/profile.d/conda.sh
conda activate myenv

srun python -u train_distributed.py
```

## PyTorch torchrun, one node

If Slurm allocates 4 GPUs:

```bash
torchrun \
  --standalone \
  --nproc_per_node=4 \
  train.py
```

Often used in a batch script:

```bash
#!/bin/bash
#SBATCH --partition=gpu
#SBATCH --nodes=1
#SBATCH --gres=gpu:4
#SBATCH --cpus-per-task=16
#SBATCH --mem=128G
#SBATCH --time=08:00:00

source ~/miniconda3/etc/profile.d/conda.sh
conda activate myenv

torchrun --standalone --nproc_per_node=4 train.py
```

The correct launch strategy depends on your framework and cluster configuration.

---

# 22. Multi-Node Jobs

Example Slurm request:

```bash
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=4
#SBATCH --gres=gpu:4
```

Useful variables:

```bash
echo "$SLURM_JOB_ID"
echo "$SLURM_JOB_NODELIST"
echo "$SLURM_NNODES"
echo "$SLURM_NTASKS"
echo "$SLURM_PROCID"
echo "$SLURM_LOCALID"
```

Expand node list:

```bash
scontrol show hostnames "$SLURM_JOB_NODELIST"
```

Multi-node distributed training is framework- and cluster-specific. Check your site's recommended NCCL, MPI, or `torchrun` launch configuration.

---

# 23. Job Monitoring

Your jobs:

```bash
squeue -u "$USER"
```

Specific job:

```bash
squeue -j 123456
```

Watch continuously:

```bash
watch -n 2 "squeue -u $USER"
```

Detailed job:

```bash
scontrol show job 123456
```

Accounting:

```bash
sacct -j 123456
```

Useful fields:

```bash
sacct -j 123456 \
  --format=JobID,JobName,Partition,State,Elapsed,AllocCPUS,ReqMem,MaxRSS,ExitCode
```

Job efficiency if installed:

```bash
seff 123456
```

Live stats:

```bash
sstat -j 123456.batch
```

Priority:

```bash
sprio -j 123456
```

---

# 24. Canceling Jobs

Cancel one job:

```bash
scancel 123456
```

Cancel all your jobs:

```bash
scancel -u "$USER"
```

Cancel jobs by name:

```bash
scancel --name=train_model
```

Cancel pending jobs only:

```bash
squeue -u "$USER" -t PENDING -h -o "%A" | xargs -r scancel
```

Use bulk cancellation carefully.

---

# 25. Slurm Job Information

Why job is pending:

```bash
squeue -j 123456 -o "%.18i %.9P %.20j %.8T %.30R"
```

Full details:

```bash
scontrol show job 123456
```

Job start estimate, if supported:

```bash
squeue --start -j 123456
```

Node details:

```bash
scontrol show node nodename
```

Partition details:

```bash
scontrol show partition gpu
```

Historical jobs:

```bash
sacct -u "$USER" --starttime today
```

Completed jobs:

```bash
sacct -u "$USER" --state=COMPLETED
```

Failed jobs:

```bash
sacct -u "$USER" --state=FAILED
```

---

# 26. Running Python Code

Normal:

```bash
python script.py
```

Unbuffered output:

```bash
python -u script.py
```

Pass arguments:

```bash
python train.py --epochs 100 --batch-size 32
```

Module:

```bash
python -m package.module
```

Run one line:

```bash
python -c "print('hello')"
```

Interactive Python:

```bash
python
```

Inspect import location:

```bash
python -c "import torch; print(torch.__file__)"
```

Inspect package version:

```bash
python -c "import torch; print(torch.__version__)"
```

Save output:

```bash
python -u train.py > train.log 2>&1
```

Append:

```bash
python -u train.py >> train.log 2>&1
```

---

# 27. Running Long Processes

Preferred on a scheduler-managed cluster:

```bash
sbatch train.slurm
```

For interactive work, use `tmux`:

```bash
tmux new -s training
```

Then request compute resources inside the session.

`nohup`:

```bash
nohup python -u train.py > train.log 2>&1 &
```

Check process:

```bash
ps aux | grep train.py
```

> `nohup` is not a substitute for requesting compute resources through the scheduler.

---

# 28. Environment Variables

Print variable:

```bash
echo "$PATH"
```

Set temporary variable:

```bash
export DATA_ROOT=/scratch/$USER/dataset
```

Use:

```bash
echo "$DATA_ROOT"
```

Set visible GPUs manually:

```bash
export CUDA_VISIBLE_DEVICES=0
```

For multiple GPUs:

```bash
export CUDA_VISIBLE_DEVICES=0,1
```

Print environment:

```bash
env
```

Search environment:

```bash
env | grep CUDA
```

Add directory to `PATH`:

```bash
export PATH="$HOME/bin:$PATH"
```

Add library path:

```bash
export LD_LIBRARY_PATH="/path/to/lib:$LD_LIBRARY_PATH"
```

Persistent Bash configuration:

```bash
nano ~/.bashrc
```

Reload:

```bash
source ~/.bashrc
```

---

# 29. Git on a Cluster

Clone:

```bash
git clone https://github.com/user/repo.git
```

SSH clone:

```bash
git clone git@github.com:user/repo.git
```

Status:

```bash
git status
```

Pull:

```bash
git pull
```

Fetch:

```bash
git fetch
```

Branches:

```bash
git branch
```

Create branch:

```bash
git switch -c experiment
```

Switch:

```bash
git switch main
```

Add:

```bash
git add .
```

Commit:

```bash
git commit -m "Update training config"
```

Push:

```bash
git push
```

First push of new branch:

```bash
git push -u origin experiment
```

Recent commits:

```bash
git log --oneline --graph --decorate -20
```

See remote:

```bash
git remote -v
```

Ignore large outputs:

```gitignore
__pycache__/
*.pyc
.venv/
.env
logs/
outputs/
checkpoints/
wandb/
*.pt
*.pth
*.ckpt
```

Do not commit credentials, API keys, private keys, or cluster passwords.

---

# 30. SCP File Transfer

Run `scp` from the machine that can reach both endpoints.

## Local → cluster

One file:

```bash
scp file.py username@cluster.edu:~/project/
```

Directory:

```bash
scp -r dataset/ username@cluster.edu:~/project/
```

Different SSH port:

```bash
scp -P 2222 file.py username@cluster.edu:~/project/
```

## Cluster → local

One file:

```bash
scp username@cluster.edu:~/project/result.txt .
```

Directory:

```bash
scp -r username@cluster.edu:~/project/results/ ./results/
```

Using SSH config alias:

```bash
scp train.py mycluster:~/project/
```

```bash
scp -r mycluster:~/project/results .
```

Preserve timestamps and modes:

```bash
scp -p file.txt mycluster:~/project/
```

Compression:

```bash
scp -C large_file mycluster:~/project/
```

---

# 31. rsync File Transfer

`rsync` is usually better than `scp` for large or repeated transfers because it can resume efficiently.

Local → cluster:

```bash
rsync -avh project/ mycluster:~/project/
```

Cluster → local:

```bash
rsync -avh mycluster:~/project/results/ ./results/
```

Show progress:

```bash
rsync -avh --progress dataset/ mycluster:/scratch/$USER/dataset/
```

Resume partial files:

```bash
rsync -avh --partial --progress dataset/ mycluster:/scratch/$USER/dataset/
```

Delete remote files not present locally:

```bash
rsync -avh --delete project/ mycluster:~/project/
```

> `--delete` can remove remote files. Use carefully.

Dry run first:

```bash
rsync -avhn --delete project/ mycluster:~/project/
```

Exclude files:

```bash
rsync -avh \
  --exclude ".git/" \
  --exclude "__pycache__/" \
  --exclude "*.pt" \
  project/ mycluster:~/project/
```

Custom SSH port:

```bash
rsync -avh -e "ssh -p 2222" project/ username@cluster.edu:~/project/
```

---

# 32. SFTP

Connect:

```bash
sftp username@cluster.edu
```

Commands inside SFTP:

```text
pwd
lpwd
ls
lls
cd remote_dir
lcd local_dir
get file.txt
get -r directory
put file.txt
put -r directory
mkdir dirname
rm file.txt
exit
```

---

# 33. Copying Through a Jump Host

SSH:

```bash
ssh -J username@gateway.edu username@compute.internal
```

SSH config:

```sshconfig
Host gateway
    HostName gateway.edu
    User username

Host internal
    HostName compute.internal
    User username
    ProxyJump gateway
```

Then:

```bash
ssh internal
```

SCP through jump host:

```bash
scp -o ProxyJump=username@gateway.edu file.txt username@compute.internal:~/project/
```

---

# 34. SSH Port Forwarding

Local port forwarding:

```bash
ssh -L 8888:localhost:8888 mycluster
```

Forward local port to a compute node through login node:

```bash
ssh -L 8888:compute123:8888 mycluster
```

Background tunnel:

```bash
ssh -N -L 8888:compute123:8888 mycluster
```

Useful for:

- Jupyter
- TensorBoard
- MLflow
- local web dashboards

---

# 35. Jupyter on a GPU Node

## Step 1: SSH to cluster

```bash
ssh mycluster
```

## Step 2: Request GPU node

```bash
srun \
  --partition=gpu \
  --gres=gpu:1 \
  --cpus-per-task=8 \
  --mem=32G \
  --time=04:00:00 \
  --pty bash
```

## Step 3: Activate environment

```bash
conda activate myenv
```

## Step 4: Start Jupyter

```bash
jupyter lab --no-browser --port=8888
```

Find compute hostname:

```bash
hostname
```

Suppose it returns:

```text
gpu017
```

## Step 5: On your local machine create tunnel

```bash
ssh -N -L 8888:gpu017:8888 mycluster
```

Then open:

```text
http://localhost:8888
```

Use the token printed by Jupyter.

Some clusters block direct login-node-to-compute-node forwarding or require a different tunnel pattern. Follow site documentation if this does not work.

---

# 36. Process Monitoring

List your processes:

```bash
ps -u "$USER"
```

Detailed:

```bash
ps aux
```

Search:

```bash
ps aux | grep python
```

Better:

```bash
pgrep -af python
```

Interactive monitor:

```bash
top
```

If installed:

```bash
htop
```

GPU processes:

```bash
nvidia-smi
```

Process tree:

```bash
pstree -p "$USER"
```

---

# 37. CPU and Memory Monitoring

Memory:

```bash
free -h
```

CPU info:

```bash
lscpu
```

Number of CPU threads:

```bash
nproc
```

Load:

```bash
uptime
```

Memory by process:

```bash
ps aux --sort=-%mem | head
```

CPU by process:

```bash
ps aux --sort=-%cpu | head
```

If available:

```bash
vmstat 1
```

---

# 38. Killing Processes

Graceful:

```bash
kill PID
```

Force:

```bash
kill -9 PID
```

Kill by name:

```bash
pkill python
```

Safer specific match:

```bash
pkill -f "python train.py"
```

See process before killing:

```bash
pgrep -af "train.py"
```

On Slurm, normally cancel the **job** instead:

```bash
scancel JOB_ID
```

---

# 39. Bash Redirection and Pipes

Overwrite stdout:

```bash
python train.py > output.log
```

Append stdout:

```bash
python train.py >> output.log
```

Redirect stderr:

```bash
python train.py 2> error.log
```

Redirect stdout + stderr:

```bash
python train.py > output.log 2>&1
```

Modern Bash shorthand:

```bash
python train.py &> output.log
```

Pipe output:

```bash
command1 | command2
```

Example:

```bash
ps aux | grep python
```

Save and display:

```bash
python train.py 2>&1 | tee train.log
```

Append with `tee`:

```bash
python train.py 2>&1 | tee -a train.log
```

Count lines:

```bash
wc -l file.txt
```

Sort:

```bash
sort file.txt
```

Unique:

```bash
sort file.txt | uniq
```

Count unique:

```bash
sort file.txt | uniq -c
```

---

# 40. Background Jobs

Run in background:

```bash
command &
```

List shell jobs:

```bash
jobs
```

Bring to foreground:

```bash
fg %1
```

Resume in background:

```bash
bg %1
```

Suspend foreground process:

```text
Ctrl+Z
```

Detach process from current shell:

```bash
disown
```

Again, for cluster compute workloads, prefer Slurm batch jobs over unmanaged background processes.

---

# 41. Bash History and Shortcuts

History:

```bash
history
```

Search history:

```text
Ctrl+R
```

Previous command:

```text
Up Arrow
```

Beginning of line:

```text
Ctrl+A
```

End of line:

```text
Ctrl+E
```

Delete current line:

```text
Ctrl+U
```

Delete word:

```text
Ctrl+W
```

Interrupt:

```text
Ctrl+C
```

Clear screen:

```text
Ctrl+L
```

Reuse previous command:

```bash
!!
```

Previous argument:

```bash
!$
```

Example:

```bash
mkdir /some/long/path
cd !$
```

---

# 42. Useful Shell Patterns

Run command only if previous succeeds:

```bash
command1 && command2
```

Run command if previous fails:

```bash
command1 || command2
```

Run sequentially regardless:

```bash
command1 ; command2
```

Loop:

```bash
for f in *.txt; do
    echo "$f"
done
```

Process multiple seeds:

```bash
for seed in 0 1 2 3 4; do
    python train.py --seed "$seed"
done
```

Brace expansion:

```bash
mkdir run_{1..10}
```

Command substitution:

```bash
echo "Host: $(hostname)"
```

Current date:

```bash
date
```

Timestamp:

```bash
date +"%Y%m%d_%H%M%S"
```

Set strict Bash mode in scripts:

```bash
set -euo pipefail
```

Meaning:

- `-e`: exit on command failure
- `-u`: error on undefined variables
- `pipefail`: pipeline fails if any stage fails

---

# 43. Data Download Commands

Download file:

```bash
wget https://example.com/file.zip
```

Choose output name:

```bash
wget -O dataset.zip https://example.com/file.zip
```

Resume:

```bash
wget -c https://example.com/large.tar.gz
```

Using curl:

```bash
curl -O https://example.com/file.zip
```

Follow redirects:

```bash
curl -L -O https://example.com/file.zip
```

Custom output:

```bash
curl -L https://example.com/file.zip -o dataset.zip
```

Only download data you are authorized to access and comply with the source's terms and your cluster policies.

---

# 44. Checksums

SHA-256:

```bash
sha256sum file.tar.gz
```

MD5:

```bash
md5sum file.tar.gz
```

Verify against expected SHA-256:

```bash
echo "EXPECTED_HASH  file.tar.gz" | sha256sum -c -
```

Compare local vs remote:

```bash
sha256sum large_file
```

Remote:

```bash
ssh mycluster "sha256sum ~/large_file"
```

---

# 45. Common Slurm Problems

## Job stays `PENDING`

Check reason:

```bash
squeue -j JOB_ID -o "%.18i %.9P %.8T %.30R"
```

Common reasons:

- `Resources`
- `Priority`
- `QOSMaxGRESPerUser`
- `AssocGrpGRES`
- `ReqNodeNotAvail`
- maintenance/reservation
- requested GPU type unavailable
- memory/time request too large

Inspect:

```bash
scontrol show job JOB_ID
```

## Job immediately fails

Check output/error:

```bash
cat logs/job-JOB_ID.out
cat logs/job-JOB_ID.err
```

Accounting:

```bash
sacct -j JOB_ID --format=JobID,State,ExitCode,Elapsed,MaxRSS
```

## Out of memory

Symptoms may include:

```text
OUT_OF_MEMORY
Killed
oom-kill
```

Increase:

```bash
#SBATCH --mem=64G
```

or reduce batch size / worker count.

## Time limit

State may show:

```text
TIMEOUT
```

Increase:

```bash
#SBATCH --time=24:00:00
```

subject to partition limits.

## Invalid partition

Check:

```bash
sinfo
```

Then update:

```bash
#SBATCH --partition=ACTUAL_PARTITION_NAME
```

## Invalid account

Check cluster documentation or:

```bash
sacctmgr show assoc user="$USER"
```

if permitted.

---

# 46. Common SSH Problems

## Permission denied

```text
Permission denied (publickey)
```

Debug:

```bash
ssh -vvv mycluster
```

Check key:

```bash
ssh-add -l
```

Explicit identity:

```bash
ssh -i ~/.ssh/id_ed25519 username@hostname
```

## Host key changed

You may see:

```text
REMOTE HOST IDENTIFICATION HAS CHANGED
```

Do not blindly remove the key. First verify with your cluster administrator that the host key legitimately changed.

After verification:

```bash
ssh-keygen -R hostname
```

## Connection drops

Add to `~/.ssh/config`:

```sshconfig
ServerAliveInterval 60
ServerAliveCountMax 5
```

Use `tmux` so your shell survives local disconnections.

---

# 47. Common CUDA / GPU Problems

## `nvidia-smi` works but PyTorch says CUDA unavailable

Check:

```bash
which python
python -c "import torch; print(torch.__version__, torch.version.cuda)"
python -c "import torch; print(torch.cuda.is_available())"
```

Likely causes:

- CPU-only PyTorch build
- incompatible environment
- wrong Python environment
- mismatched CUDA-related dependencies

## GPU not visible

Check:

```bash
echo "$CUDA_VISIBLE_DEVICES"
nvidia-smi
```

Verify that you actually requested a GPU through Slurm.

## CUDA out of memory

Typical error:

```text
CUDA out of memory
```

Possible actions:

- reduce batch size
- reduce image/input resolution
- reduce sequence length
- use gradient accumulation
- use mixed precision
- release unused tensors
- inspect competing processes with `nvidia-smi`

## Check GPU process memory

```bash
nvidia-smi
```

Detailed compute-app query:

```bash
nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv
```

---

# 48. Recommended Project Layout

Example:

```text
my_project/
├── README.md
├── requirements.txt
├── environment.yml
├── configs/
├── data/
├── logs/
├── outputs/
├── checkpoints/
├── scripts/
│   ├── train.sh
│   └── evaluate.sh
├── slurm/
│   ├── train.slurm
│   └── eval.slurm
└── src/
    ├── train.py
    ├── evaluate.py
    └── utils.py
```

Keep large datasets and checkpoints out of Git when possible.

---

# 49. End-to-End Example

## Local machine

Clone your repository:

```bash
git clone git@github.com:USERNAME/PROJECT.git
cd PROJECT
```

Copy to cluster:

```bash
rsync -avh --exclude ".git/" ./ mycluster:~/projects/PROJECT/
```

Connect:

```bash
ssh mycluster
```

## On login node

```bash
cd ~/projects/PROJECT
mkdir -p logs outputs checkpoints
```

Start tmux:

```bash
tmux new -s project
```

Inspect partitions:

```bash
sinfo
```

Load modules:

```bash
module purge
module load cuda
```

Activate Conda:

```bash
source ~/miniconda3/etc/profile.d/conda.sh
conda activate myenv
```

Request GPU:

```bash
srun \
  --partition=gpu \
  --gres=gpu:1 \
  --cpus-per-task=8 \
  --mem=32G \
  --time=04:00:00 \
  --pty bash
```

Check allocation:

```bash
hostname
nvidia-smi
echo "$CUDA_VISIBLE_DEVICES"
```

Run training:

```bash
python -u src/train.py \
  --config configs/train.yaml \
  2>&1 | tee logs/train.log
```

Monitor:

```bash
watch -n 2 nvidia-smi
```

In another tmux pane:

```bash
tail -f logs/train.log
```

Exit compute node:

```bash
exit
```

For a longer run, create a batch job:

```bash
cat > slurm/train.slurm <<'EOF'
#!/bin/bash
#SBATCH --job-name=mytrain
#SBATCH --partition=gpu
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=12:00:00
#SBATCH --output=logs/%x-%j.out
#SBATCH --error=logs/%x-%j.err

set -euo pipefail

module purge
module load cuda

source ~/miniconda3/etc/profile.d/conda.sh
conda activate myenv

echo "Job: $SLURM_JOB_ID"
echo "Node: $(hostname)"
nvidia-smi

python -u src/train.py --config configs/train.yaml
EOF
```

Submit:

```bash
sbatch slurm/train.slurm
```

Monitor:

```bash
squeue -u "$USER"
```

Check logs:

```bash
tail -f logs/mytrain-JOB_ID.out
```

After completion, copy results to local machine.

Run this **from your local machine**:

```bash
rsync -avh --progress mycluster:~/projects/PROJECT/outputs/ ./outputs/
```

or:

```bash
scp -r mycluster:~/projects/PROJECT/outputs ./outputs
```

---

# 50. Minimal Daily Cheat Sheet

## Connect

```bash
ssh mycluster
```

## Persistent shell

```bash
tmux new -s work
tmux attach -t work
```

## Navigate

```bash
pwd
ls -lah
cd ~/project
```

## Environment

```bash
module avail
module load cuda
conda activate myenv
which python
```

## GPU allocation

```bash
srun --partition=gpu --gres=gpu:1 --cpus-per-task=8 --mem=32G --time=04:00:00 --pty bash
```

## Verify GPU

```bash
hostname
nvidia-smi
echo "$CUDA_VISIBLE_DEVICES"
```

## Run

```bash
python -u train.py
```

## Run with log

```bash
python -u train.py 2>&1 | tee train.log
```

## Submit batch job

```bash
sbatch train.slurm
```

## Queue

```bash
squeue -u "$USER"
```

## Job details

```bash
scontrol show job JOB_ID
```

## Cancel

```bash
scancel JOB_ID
```

## GPU monitor

```bash
watch -n 1 nvidia-smi
```

## Logs

```bash
tail -f logs/job.log
```

## Disk

```bash
df -h
du -sh *
```

## Local → cluster

```bash
scp file.py mycluster:~/project/
```

```bash
rsync -avh --progress project/ mycluster:~/project/
```

## Cluster → local

```bash
scp -r mycluster:~/project/results .
```

```bash
rsync -avh --progress mycluster:~/project/results/ ./results/
```

## Exit

```bash
exit
```

---

# Slurm Batch Template

Copy and edit this:

```bash
#!/bin/bash
#SBATCH --job-name=my_job
#SBATCH --partition=gpu
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=08:00:00
#SBATCH --output=logs/%x-%j.out
#SBATCH --error=logs/%x-%j.err

set -euo pipefail

echo "=========================================="
echo "Job ID:       $SLURM_JOB_ID"
echo "Job name:     $SLURM_JOB_NAME"
echo "Node:         $(hostname)"
echo "Start time:   $(date)"
echo "Working dir:  $(pwd)"
echo "=========================================="

module purge
module load cuda

source ~/miniconda3/etc/profile.d/conda.sh
conda activate myenv

echo "Python: $(which python)"
python --version

echo "GPU information:"
nvidia-smi

python -u train.py

echo "=========================================="
echo "Finished: $(date)"
echo "=========================================="
```

Before submitting:

```bash
mkdir -p logs
sbatch train.slurm
```

---

# PBS / Torque Quick Translation

Some clusters use PBS instead of Slurm.

| Slurm | PBS/Torque |
|---|---|
| `sbatch job.sh` | `qsub job.sh` |
| `squeue` | `qstat` |
| `scancel JOBID` | `qdel JOBID` |
| `#SBATCH ...` | `#PBS ...` |

Example PBS-style script:

```bash
#!/bin/bash
#PBS -N train
#PBS -l select=1:ncpus=8:ngpus=1:mem=32gb
#PBS -l walltime=08:00:00
#PBS -o train.out
#PBS -e train.err

cd "$PBS_O_WORKDIR"

module load cuda
source ~/miniconda3/etc/profile.d/conda.sh
conda activate myenv

nvidia-smi
python -u train.py
```

Exact PBS resource syntax varies by cluster.

---

# Good Cluster Habits

1. **Use the scheduler** for CPU/GPU-intensive work.
2. **Do not train on login nodes** unless explicitly allowed.
3. Use **`tmux`** or **`screen`** for interactive sessions.
4. Use **`sbatch`** for long-running experiments.
5. Request realistic CPU, RAM, GPU, and wall-clock resources.
6. Use **`rsync`** for large/repeated transfers.
7. Keep code in Git; keep large datasets/checkpoints outside Git.
8. Write logs to predictable directories.
9. Record job IDs, configs, seeds, and commit hashes for reproducibility.
10. Check storage quotas before launching large experiments.
11. Clean old checkpoints/logs when no longer needed.
12. Never commit passwords, tokens, SSH private keys, or credentials.
13. Verify cluster-specific partition, account, QoS, and GPU naming.
14. Cancel jobs you no longer need.
15. Prefer reproducible environment files such as `environment.yml` or `requirements.txt`.

---

# Useful One-Liners

Current user:

```bash
whoami
```

Current host:

```bash
hostname
```

Current directory:

```bash
pwd
```

Date:

```bash
date
```

GPU:

```bash
nvidia-smi
```

Python:

```bash
which python && python --version
```

Git commit:

```bash
git rev-parse --short HEAD
```

Your Slurm jobs:

```bash
squeue -u "$USER"
```

Largest directories:

```bash
du -sh * | sort -h
```

Find large files:

```bash
find . -type f -size +1G -printf '%s %p\n' | sort -nr | head
```

Count files:

```bash
find . -type f | wc -l
```

Monitor log:

```bash
tail -f train.log
```

Monitor GPU:

```bash
watch -n 1 nvidia-smi
```

Search code:

```bash
grep -Rni "keyword" .
```

Transfer project:

```bash
rsync -avh --progress ./ mycluster:~/project/
```

Download results:

```bash
rsync -avh --progress mycluster:~/project/results/ ./results/
```

---

## License

Use, modify, and redistribute this cheat sheet freely for personal, research, or educational use.
