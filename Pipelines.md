## Corpora Preprocessing
```
python -m ngram --action=preprocess [see args below]
```
Prepares text corpora for model training.

> --input_folder: str, REQUIRED

A folder of text corpora to preprocess, may be nested.

> --output_folder: str, REQUIRED

A folder to place the preprocessed corpora in. By default, the same structure as the input_folder will be reconstructed in the output_folder. You can change this behavior with combine_files_as.

> --combine_files_as: str, default=None

By default, the same structure as the input_folder will be reconstructed in the output_folder. Provide a filename here to create a single file in the output folder that contains all of the preprocessed corpora.

> --disable_tqdm: bool, default=False

Disables the progress bar. Recommended if the log is being saved (like on OpenMind).

## Model Training
```
python -m ngram --action=train [see args below]
```
Trains a model on preprocessed corpora.

> --model_file: str, REQUIRED

File to save the model to. If the model already exists, this will further train the same model.

> --read_from: str, REQUIRED

A file or a folder of files (may be nested) that contain preprocessed text to train on. Each sentence should be a separate line.

> --orders: List[int], default=[1,2,3,4]

The ngram orders to train the model with.

> --include_sentence_boundaries: bool, default=False

If true, will add sentence beginning and ending tokens (\<S> and \</S>) to each line.

> --min_counts: List[int], default=None

Prunes the model according to minimum counts for each order. Combines the pruned token counts into an unknown (\<UNK>) token.

> --disable_tqdm: bool, default=False

Disables the progress bar. Recommended if the log is being saved (like on OpenMind).

## Stimuli Analysis
```
python -m ngram --action=analyze [see args below]
```
Analyzes a file of potential stimuli with a trained ngram model.

> --model_file: str, REQUIRED

File for the model to use for analysis.

> --input_file: str, REQUIRED

CSV File of stimuli for the model to analyze.

> --output_file: str, REQUIRED

CSV File to save the analyzed stimuli to.

> --columns_for_analysis: List[str], default=["high_item", "low_item"]

The CSV column names that hold the stimuli for analysis. If given one column, the analysis will be of the individual sentences. If given two columns, the analysis will be of the stimuli pairs.

> --min_counts: List[int], default=None

Only includes counts above the minimum for each order when computing the percentiles (part of the analysis).  

> --chop_percent: float, default=0.0

Removes this percent of the least frequent ngrams before computing the percentiles (part of the analysis). This is not as a decimal, so 5.0 corresponds to 5%.

> --omit_unk: bool, default=False

Whether to omit the log-probability associated with an <UNK> token when computing the estimated log-probability of the sentence.

> --disable_tqdm: bool, default=False

Disables the progress bar. Recommended if the log is being saved (like on OpenMind).

## Stimuli Construction
```
python -m ngram --action=construct [see args below]
```
Constructs and then analyzes a file of potential stimuli with a trained ngram model.

> --model_file: str, REQUIRED

File for the model to use for the construction (and analysis).

> --output_file: str, REQUIRED

CSV File to save the constructed stimuli to.

> --length: int, default=4

Number of words to make each stimulus item.

> --n_candidates: int, default=None

Maximum number of candidate stimuli pairs to construct. None means no limit.

> --max_per_prefix: int, default=None

Maximum number of sentences with same prefix to pair up as candidate stimuli pairs. Results in up to $n \choose 2$ pairs of similar form.

> --min_candidate_fpm: float, default=0.0

Minimum frequency per million for a candidate stimuli item.

> --disable_tqdm: bool, default=False

Disables the progress bar. Recommended if the log is being saved (like on OpenMind).

> --do_analysis: bool, default=False

Will run stimuli pair analysis on the constructed candidates. See below analysis-specific arguments.

> --min_counts: List[int], default=None

Only includes counts above the minimum for each order when computing the percentiles (part of the analysis).  

> --chop_percent: float, default=0.0

Removes this percent of the least frequent ngrams before computing the percentiles (part of the analysis). This is not as a decimal, so 5.0 corresponds to 5%.

## Stimuli Extension
```
python -m ngram --action=extend [see args below]
```
Takes a file of sentences and extends them to reach a given length with a trained ngram model.

> --model_file: str, REQUIRED

File for the model to use for extension (and analysis).

> --input_file: str, REQUIRED

CSV File containing the initial sentences.

> --sentence_column: str, REQUIRED

The column name for the sentences in the input_file CSV.

> --output_file: str, REQUIRED

CSV File to save the extended sentences to.

> --length: int, default=4

Number of words to make each sentence.

> --preferred_order: int, default=None

The order to use for the next-token conditional distribution. If none, will use the largest in the model that does not exceed the length of the current ngram plus one (for the new token).

> --flexible_order: bool, default=True

Determines the behavior when the conditional distribution contains no next tokens. If true, will progressively try lower orders in the model. If false, will stop and return \<FILLER> for the remaining tokens to add.

> --min_prob: float, default=0.0

Will only consider adding tokens with conditional probability above or equal to this value.

> --max_prob: float, default=1.0

Will only consider adding tokens with conditional probability below or equal to this value.

> --extend_mode: str, default="sample"

Method for selecting next tokens. If "sample", will sample tokens according to their probabilities. If "minimize" or "maximize", will deterministically select the lowest or highest probability token.

> --sampling_seed: int, default=None

Seed for the random sampling. Only relevant if extend_mode="sample".

> --disable_tqdm: bool, default=False

Disables the progress bar. Recommended if the log is being saved (like on OpenMind).

> --do_analysis: bool, default=False

Will run analysis on the extended sentences. See below analysis-specific arguments.

> --min_counts: List[int], default=None

Only includes counts above the minimum for each order when computing the percentiles (part of the analysis).  

> --chop_percent: float, default=0.0

Removes this percent of the least frequent ngrams before computing the percentiles (part of the analysis). This is not as a decimal, so 5.0 corresponds to 5%.

> --omit_unk: bool, default=False

Whether to omit the log-probability associated with an <UNK> token when computing the estimated log-probability of the sentence (part of the analysis).