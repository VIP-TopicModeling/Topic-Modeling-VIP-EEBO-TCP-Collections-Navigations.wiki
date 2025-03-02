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


# Using PACE ICE
TODO