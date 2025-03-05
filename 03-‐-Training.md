Before training, you must run preprocessing scripts to prepare files that will be used during training. See the Preprocessing document for more detail.

# Logging
You can use Weights and Biases to log training data, by settings `--use_wandb` to applicable scripts.
To automate login by setting the `WANDB_API_KEY` environment variable, for example in `.env` file (see `.env.example` for reference).

# Models
## pLSI
The `plsi.py` script runs the Probabilistic Latent Semantic Analysis (PLSI) algorithm on preprocessed data.

**Important Notes:**
- The script expects two CSV files in the specified `--input_dir`: `count_vectors.csv` and `tfidf.csv`.  
- Both files must have identical dimensions as they represent different representations (raw counts vs. TF-IDF) of the same document-word matrix.  
- These CSV files can be generated using the `preprocess.py` script as shown above.
- The output files, `PLSI_P_dz_*.csv` and `PLSI_P_zw_*.csv`, are used as inputs to the `visualization.py` script. Ensure they are stored in the expected output directory.

#### Command-line Arguments

- **--topics** *int*  
  Number of topics to discover. Default is `10`.

- **--verbose** *flag*  
  Enable verbose printing for debugging purposes (currently not active).

- **--input_dir** *str*  
  Path to the directory containing the input CSV files (`count_vectors.csv` and `tfidf.csv`).  
  Default is `/out/vectors`.

- **--output_dir** *str*  
  Path to the directory where the output files will be saved.  
  Default is `vectors_in_csv/plsi_vectors`.  
  **Note:** The generated output files will be used as inputs to `visualization.py`.

- **--max_iter** *int*  
  Maximum number of EM iterations to perform. Default is `50`.

- **--tol** *float*  
  Convergence threshold based on the change in log-likelihood between iterations. Default is `1e-5`.

- **--pct_docs** *float*  
  Percentage of documents to use from the input CSV files (range: `0-100`). Default is `100`.  
  Use this parameter to run the algorithm on a subset of the data for faster experimentation.

- **--matrix_type** *str*  
  Specify which matrix to use for running PLSI. Options are `tfidf` (default), `count`, and `tfidf_reweighted_count_vectors`.
  This selects whether the algorithm processes the TF-IDF matrix or the count vectors.
  Loglikelihood is computed using count vectors even if you select `tfidf`.
  If you select `tfidf_reweighted_count_vectors`, this will replace the count vectors.

- **--use_wandb**
  Flag to set whether to log to Weights & Biases

- **--wandb_project**
  Wandb project name if using it; default: "VIP-Topic-Modelling-pLSI"

#### Example Usage

```sh
python plsi.py --topics 10 --input_dir out/vectors --output_dir vectors_in_csv/plsi_vectors --max_iter 100 --tol 1e-5 --pct_docs 100 --matrix_type count
```

In this example, the script runs with 10 topics on the count vectors (using 100% of the documents), with up to 100 iterations and a tolerance of `1e-5`. It runs for approximately 1 minute and 50 seconds (1.09s/it).

## LSI
The `lsi.py` script runs the Latent Semantic Analysis (LSA) algorithm on preprocessed data.

**Important Notes:**
- The script expects two CSV files in the specified `--input_dir`: `count_vectors.csv` and `tfidf.csv`.
- Both files must have identical dimensions as they represent different representations (raw counts vs. TF-IDF) of the same document-word matrix.
- These CSV files can be generated using the `preprocess.py` script as shown above.
- The output files vary depending on the `--output_type` argument:
  - If `--output_type` is set to `prob` (default), the output files `LSI_P_dz_*.csv` and `LSI_P_zw_*.csv` (probability files) are saved. These are used as inputs to the `visualization.py` script.
  - If `--output_type` is set to `svd`, the output files `LSI_U_*.csv`, `LSI_S_*.csv`, and `LSI_Vt_*.csv` (SVD files) are saved for further inspection.

#### Command-line Arguments

- **--topics** *int*  
  Number of topics to discover. Default is `10`.

- **--verbose** *flag*  
  Enable verbose logging for debugging purposes (currently not active).

- **--input_dir** *str*  
  Path to the directory containing the input CSV files (`count_vectors.csv` and `tfidf.csv`).  
  Default is `out/vectors`.

- **--output_dir** *str*  
  Path to the directory where the output files will be saved.  
  Default is `out/lsi_vectors`.

- **--pct_docs** *float*  
  Percentage of documents to use from the input CSV files (range: `0-100`). Default is `100`.  
  Use this parameter to run the algorithm on a subset of the data for faster experimentation.

- **--matrix_type** *str*  
  Specify which matrix to use for running LSA. Options are `tfidf` (default) or `count`.  
  This selects whether the algorithm processes the TF-IDF matrix or the count vectors.

- **--output_type** *str* (**not implemented**)
  Specify the type of output files to save. Options are:
  - `prob` (default): Save probability files (document-topic and topic-word distributions).
  - `svd`: Save SVD files (U, S, and Vt matrices) for further inspection.

#### Example Usage

```sh
python lsi.py --topics 10 --input_dir out/vectors --output_dir vectors_in_csv/lsi_vectors --pct_docs 100 --matrix_type count --output_type prob
```

In this example, the script runs with 10 topics on the count vectors (using 100% of the documents) and saves the probability files. It takes less than 2 seconds.

## Using PACE-ICE

### 1. Why Use PACE ICE?

PACE ICE provides better CPUs (and potentially GPUs if needed) than a typical local machine. For instance, running `plsi.py` locally on a MacBook Air might take 5 hours (for 10 topics and 100 iterations). On PACE ICE, you can reduce this to around 30 minutes when fully utilizing the available resources.

### 2. Logging In

To log in to PACE ICE, use the following command:

```bash
ssh <your_gt_username>@login-ice.pace.gatech.edu
```

You'll be prompted for your GT password. Once logged in, you can move to the `scratch/` folder and clone any repository you need:

```bash
cd scratch

git clone https://github.com/VIP-TopicModeling/Topic-Modeling-VIP-EEBO-TCP-Collections-Navigations.git
```

Now you are ready to leverage the powerful compute resources of PACE ICE.

### 3. What is a Job?

Unlike running Python scripts locally, on PACE ICE you submit jobs via SLURM scripts. Below is an example SLURM script (run_plsi.sbatch) to run plsi.py:

```batch
#!/bin/bash

#SBATCH -J plsi_job                # Job name
#SBATCH --account=coc              # Account
#SBATCH -N 1                       # 1 node
#SBATCH --ntasks-per-node=1        # 1 task per node
#SBATCH --cpus-per-task=24         # Use all 24 cores
#SBATCH --mem=32G                  # Request 32 GB memory
#SBATCH -t 4:00:00                 # Time limit (4 hours)
#SBATCH -q coe-ice                 # Partition
#SBATCH -o Report-%j.out           # Output file
#SBATCH --mail-type=BEGIN,END,FAIL # Email notifications
#SBATCH --mail-user=<your_gt_email_address>

# Load Anaconda module
module load anaconda3/2022.05.0.1

# Activate the vip-ted environment
source activate vip-ted

# Maximize CPU usage for numpy and related libraries
export OMP_NUM_THREADS=24
export MKL_NUM_THREADS=24
export NUMEXPR_NUM_THREADS=24
export OPENBLAS_NUM_THREADS=24

# Set parameters
N_TOPICS=20
MAX_ITER=100

# Create wandb project name
WANDB_PROJECT="VIP-Topic-Modelling-pLSI-T${N_TOPICS}-I${MAX_ITER}"

# Optional: Verify CPU usage
echo "Running on $(nproc) cores"
echo "Wandb project: ${WANDB_PROJECT}"

# Run plsi.py with wandb logging
time python plsi.py \
    --topics ${N_TOPICS} \
    --input_dir out/vocab100k_unweighted \
    --output_dir out/vocab100k_unweighted/ \
    --max_iter ${MAX_ITER} \
    --tol 1e-5 \
    --pct_docs 100 \
    --matrix_type count \
    --use_wandb \
    --wandb_project "${WANDB_PROJECT}" \
    2>&1 | sed 's/\r/\n/g' > Report-$SLURM_JOB_ID.out
```

### 4. Setting Up Your Anaconda Environment

Before submitting SLURM jobs that depend on Python libraries, you should set up a conda environment on a compute node (not on the login node). Here's an example sequence of commands:

```bash
# Allocate a compute node for 1 hour
salloc -N1 --ntasks-per-node=1 -t1:00:00

# Once you are on the compute node, load Anaconda
module load anaconda3/2022.05.0.1

# Create and activate an environment
conda create -n vip-ted python=3.10
source activate vip-ted

# Install required libraries
conda install numpy pandas tqdm nltk scipy
pip install wandb  # For logging experiments
python -c "import nltk; nltk.download('wordnet')"

# Verify installations
python -c 'import numpy, pandas, tqdm, nltk, scipy; print("All dependencies installed!")'
python -c 'import sys; print(sys.version)'

# Exit the compute node
exit
```

Once the conda environment is set up, you can use it in your SLURM scripts by loading the Anaconda module and running:

```bash
source activate vip-ted
```

### 5. Submitting the job
- Submit the job from the login node (the node you land on after ssh):

```bash
sbatch run_plsi.sbatch
```

- Check the job status:
```bash
squeue
```

- Cancel a job:
```bash
scancel <job_number>
```

### 6. Using files in pace-ice-scripts folder
Whenever you are running a file in this folder, your working directory should be this folder. Run the three files in their pipeline order as shown below:

```bash
cd pace-ice-scripts

# Step 1: Preprocess the data
# Note: This requires the parsed texts directory
sbatch run_preprocess.sbatch

# Step 2: Run PLSI algorithm
sbatch run_plsi.sbatch

# Step 3: Generate visualizations
sbatch run_visualization.sbatch
```

Important Parameters:
- For `run_preprocess.sbatch`: Make sure `--parsed_texts_dir` points to your parsed texts directory
- For `run_plsi.sbatch`: Adjust `N_TOPICS` and `MAX_ITER` as needed
- For `run_visualization.sbatch`: The visualization will use the same number of topics as specified in the PLSI step

### 7. Summary of Key Points
- Use More Powerful Hardware: Make sure you are leveraging better CPUs (or GPUs) on PACE ICE rather than running locally.
- Submit Jobs via SLURM: You don't typically run Python scripts directly at the command line; you create an .sbatch script and submit it with sbatch.
- Set Up Conda Environment on Compute Nodes: Allocate a node with salloc and install the necessary Python libraries. Then reference that environment in your scripts.
- Monitor and Manage Jobs: Use squeue to check the status of your jobs and scancel <job_number> if you need to terminate one.
- Pipeline Order: Always run the scripts in order (preprocess → plsi → visualization) as each step depends on the output of the previous step.

That's it! You now have the basic workflow for using PACE ICE effectively.

