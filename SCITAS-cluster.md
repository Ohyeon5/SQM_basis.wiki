1. Make sure you are on the EPFL network. If you are working off-campus, you can use the AnyConnect client to connect to the EPFL VPN (address is `vpn.epfl.ch`).

2. Connect by SSH to one of the clusters via its login node. For instance, to connect to Izar: `ssh -X <username>@izar.epfl.ch`.

3. Clone the repository in your home folder: `git clone git@github.com:Ohyeon5/SQM_basis.git`.

4. Change the working directory to that of the repo: `cd SQM_basis`.

4. Submit a job with the job script present in the repo: `sbatch run_config_2.run`. 