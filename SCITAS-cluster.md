1. Make sure you are on the EPFL network. If you are working off-campus, you can use the AnyConnect client to connect to the EPFL VPN (address is `vpn.epfl.ch`).

2. Connect by SSH to one of the clusters via its login node. For instance, to connect to Izar: `ssh -X <username>@izar.epfl.ch`.

3. Clone the repository in your home folder: `git clone git@github.com:Ohyeon5/SQM_basis.git`.

4. Change the working directory to that of the repo: `cd SQM_basis`.

5. Check which modules you need to load by first running: `module spider python`, then running `module spider python/<desired_semver_number>`.

6. Load the required modules on one of the lines from the previous step, e.g.: `module load gcc/8.4.0 python 3.7.7`.

7. Create a virtual environment to run your jobs in: `virtualenv --system-site-packages venvs/<name_of_virtual_environment>`.

8. Activate the virtual environment: `source venvs/<name_of_virtual_environment>/bin/activate`.

9. Install all needed packages using: `pip install --no-cache-dir <package>`.

As a reference, the needed packages are: `pytorch_lightning`, `wandb`, `imageio`, `hydra`, `scikit-image`, `moviepy`, `imageio`.

**WARNING**: `hydra` should be installed using `pip install --no-cache-dir hydra-core --upgrade`.

10. Configure Weights & Biases: `wandb login`.

11. Submit a job with the job script present in the repo: `sbatch run_config_2.run`.

12. Check its status in your queue using `Squeue`, or its output by running the `show_last_job.sh` script.