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


Reasoned about PACE ICE usage for 18 seconds

Below is the complete file with the sections after **\# Using PACE ICE** updated for clearer formatting and fixed HTML entities:

* * *

Before training, you must run preprocessing scripts to prepare files that will be used during training. See the Preprocessing document for more detail.

Logging
=======

You can use Weights and Biases to log training data, by setting `--use_wandb` on applicable scripts.  
To automate login by setting the `WANDB_API_KEY` environment variable, for example in a `.env` file (see `.env.example` for reference).

Models
======

pLSI
----

The `plsi.py` script runs the Probabilistic Latent Semantic Analysis (PLSI) algorithm on preprocessed data.

**Important Notes:**

*   The script expects two CSV files in the specified `--input_dir`: `count_vectors.csv` and `tfidf.csv`.
*   Both files must have identical dimensions as they represent different representations (raw counts vs. TF-IDF) of the same document-word matrix.
*   These CSV files can be generated using the `preprocess.py` script as shown above.
*   The output files, `PLSI_P_dz_*.csv` and `PLSI_P_zw_*.csv`, are used as inputs to the `visualization.py` script. Ensure they are stored in the expected output directory.

#### Command-line Arguments

*   **\--topics** _int_  
    Number of topics to discover. Default is `10`.
    
*   **\--verbose** _flag_  
    Enable verbose printing for debugging purposes (currently not active).
    
*   **\--input\_dir** _str_  
    Path to the directory containing the input CSV files (`count_vectors.csv` and `tfidf.csv`).  
    Default is `/out/vectors`.
    
*   **\--output\_dir** _str_  
    Path to the directory where the output files will be saved.  
    Default is `vectors_in_csv/plsi_vectors`.  
    **Note:** The generated output files will be used as inputs to `visualization.py`.
    
*   **\--max\_iter** _int_  
    Maximum number of EM iterations to perform. Default is `50`.
    
*   **\--tol** _float_  
    Convergence threshold based on the change in log-likelihood between iterations. Default is `1e-5`.
    
*   **\--pct\_docs** _float_  
    Percentage of documents to use from the input CSV files (range: `0-100`). Default is `100`.  
    Use this parameter to run the algorithm on a subset of the data for faster experimentation.
    
*   **\--matrix\_type** _str_  
    Specify which matrix to use for running PLSI. Options are `tfidf` (default), `count`, and `tfidf_reweighted_count_vectors`.  
    This selects whether the algorithm processes the TF-IDF matrix or the count vectors.  
    Loglikelihood is computed using count vectors even if you select `tfidf`.  
    If you select `tfidf_reweighted_count_vectors`, this will replace the count vectors.
    
*   **\--use\_wandb**  
    Flag to set whether to log to Weights & Biases
    
*   **\--wandb\_project**  
    Wandb project name if using it; default: "VIP-Topic-Modelling-pLSI"
    

#### Example Usage

`python plsi.py --topics 10 --input_dir out/vectors --output_dir vectors_in_csv/plsi_vectors --max_iter 100 --tol 1e-5 --pct_docs 100 --matrix_type count`

In this example, the script runs with 10 topics on the count vectors (using 100% of the documents), with up to 100 iterations and a tolerance of `1e-5`. It runs for approximately 1 minute and 50 seconds (1.09s/it).

LSI
---

The `lsi.py` script runs the Latent Semantic Analysis (LSA) algorithm on preprocessed data.

**Important Notes:**

*   The script expects two CSV files in the specified `--input_dir`: `count_vectors.csv` and `tfidf.csv`.
*   Both files must have identical dimensions as they represent different representations (raw counts vs. TF-IDF) of the same document-word matrix.
*   These CSV files can be generated using the `preprocess.py` script as shown above.
*   The output files vary depending on the `--output_type` argument:
    *   If `--output_type` is set to `prob` (default), the output files `LSI_P_dz_*.csv` and `LSI_P_zw_*.csv` (probability files) are saved. These are used as inputs to the `visualization.py` script.
    *   If `--output_type` is set to `svd`, the output files `LSI_U_*.csv`, `LSI_S_*.csv`, and `LSI_Vt_*.csv` (SVD files) are saved for further inspection.

#### Command-line Arguments

*   **\--topics** _int_  
    Number of topics to discover. Default is `10`.
    
*   **\--verbose** _flag_  
    Enable verbose logging for debugging purposes (currently not active).
    
*   **\--input\_dir** _str_  
    Path to the directory containing the input CSV files (`count_vectors.csv` and `tfidf.csv`).  
    Default is `out/vectors`.
    
*   **\--output\_dir** _str_  
    Path to the directory where the output files will be saved.  
    Default is `out/lsi_vectors`.
    
*   **\--pct\_docs** _float_  
    Percentage of documents to use from the input CSV files (range: `0-100`). Default is `100`.  
    Use this parameter to run the algorithm on a subset of the data for faster experimentation.
    
*   **\--matrix\_type** _str_  
    Specify which matrix to use for running LSA. Options are `tfidf` (default) or `count`.  
    This selects whether the algorithm processes the TF-IDF matrix or the count vectors.
    
*   **\--output\_type** _str_ (**not implemented**)  
    Specify the type of output files to save. Options are:
    
    *   `prob` (default): Save probability files (document-topic and topic-word distributions).
    *   `svd`: Save SVD files (U, S, and Vt matrices) for further inspection.

#### Example Usage

`python lsi.py --topics 10 --input_dir out/vectors --output_dir vectors_in_csv/lsi_vectors --pct_docs 100 --matrix_type count --output_type prob`

In this example, the script runs with 10 topics on the count vectors (using 100% of the documents) and saves the probability files. It takes less than 2 seconds.

#Using PACE ICE
==============

1\. Logging In
--------------

To log in to PACE ICE, use the following command:

`ssh <your_gt_username>@login-ice.pace.gatech.edu`

You’ll be prompted for your GT password. Once logged in, move to the `scratch/` folder and clone any repository you need:

`cd scratch git clone https://github.com/VIP-TopicModeling/Topic-Modeling-VIP-EEBO-TCP-Collections-Navigations.git`

You are now ready to leverage the powerful compute resources of PACE ICE.

2\. Why Use PACE ICE?
---------------------

PACE ICE provides better CPUs (and potentially GPUs if needed) than a typical local machine. For instance, running `plsi.py` locally on a MacBook Air might take 5 hours (for 10 topics and 100 iterations). On PACE ICE, you can reduce this to around 30 minutes when fully utilizing the available resources.

3\. Submitting a Job
--------------------

Unlike running Python scripts locally, on PACE ICE you submit jobs via SLURM scripts. Below is an example SLURM script (`run_plsi.sbatch`) to run `plsi.py`:

`#!/bin/bash  #SBATCH -J plsi_job                # Job name #SBATCH --account=coc              # Account #SBATCH -N 1                       # 1 node #SBATCH --ntasks-per-node=1        # 1 task per node #SBATCH --cpus-per-task=24         # Use all 24 cores #SBATCH --mem=700G                 # Request 700 GB #SBATCH -t 4:00:00                 # Time limit (4 hours) #SBATCH -q coe-ice                 # Partition #SBATCH -o Report-%j.out           # Output file #SBATCH --mail-type=BEGIN,END,FAIL # Email notifications #SBATCH --mail-user=tpark309@gatech.edu  # Load Anaconda module module load anaconda3/2022.05.0.1  # Activate the vip-ted environment source activate vip-ted  # Maximize CPU usage for numpy and related libraries export OMP_NUM_THREADS=24 export MKL_NUM_THREADS=24 export NUMEXPR_NUM_THREADS=24 export OPENBLAS_NUM_THREADS=24  # Set parameters N_TOPICS=20 MAX_ITER=100  # Create wandb project name WANDB_PROJECT="VIP-Topic-Modelling-pLSI-T${N_TOPICS}-I${MAX_ITER}"  # Optional: Verify CPU usage echo "Running on $(nproc) cores" echo "Wandb project: ${WANDB_PROJECT}"  # Run plsi.py with wandb logging time python plsi.py \     --topics ${N_TOPICS} \     --input_dir out/vocab100k_unweighted \     --output_dir out/vocab100k_unweighted/ \     --max_iter ${MAX_ITER} \     --tol 1e-5 \     --pct_docs 100 \     --matrix_type count \     --use_wandb \     --wandb_project "${WANDB_PROJECT}" \     2>&1 | sed 's/\r/\n/g' > Report-$SLURM_JOB_ID.out`

### Running the Script

1.  **Submit the job** from the login node (the node you land on after `ssh`):
    
    `sbatch run_plsi.sbatch`
    
2.  **Check the job status**:
    
    `squeue`
    
    This command shows all queued/running jobs.
    
3.  **Cancel a job**:
    
    `scancel <job_number>`
    

4\. Setting Up Your Anaconda Environment
----------------------------------------

Before submitting SLURM jobs that depend on Python libraries, set up a conda environment on a **compute node** (not on the login node). Here’s an example sequence of commands:

`# Allocate a compute node for 1 hour salloc -N1 --ntasks-per-node=1 -t1:00:00  # Once you are on the compute node, load Anaconda module load anaconda3/2022.05.0.1  # Create and activate an environment conda create -n vip-ted python=3.10 source activate vip-ted  # Install libraries conda install numpy pandas tqdm nltk python -c "import nltk; nltk.download('wordnet')" python -c 'import numpy, pandas, tqdm, nltk; print("All good!")' python -c 'import sys; print(sys.version)' python -c 'import scipy; print("All good!")'  # Exit the compute node exit`

Once the conda environment is set up, use it in your SLURM scripts by loading the Anaconda module and running:

`source activate vip-ted`

(as shown in the example `run_plsi.sbatch`).

5\. Summary of Key Points
-------------------------

1.  **Use More Powerful Hardware**: Leverage the better CPUs (or GPUs) on PACE ICE rather than running locally.
2.  **Submit Jobs via SLURM**: Rather than running Python scripts directly at the command line, create an `.sbatch` script and submit it with `sbatch`.
3.  **Set Up Conda Environment on Compute Nodes**: Allocate a node with `salloc`, install the necessary Python libraries, and reference that environment in your scripts.
4.  **Monitor and Manage Jobs**: Use `squeue` to check job status and `scancel <job_number>` if you need to terminate a job.

* * *

This revised file retains all original content while addressing formatting issues and replacing HTML entities with their literal representations in the sections after **\# Using PACE ICE**.