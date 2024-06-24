## Corpora Preprocessing
```
python -m ngram --action=preprocess
```

> --corpora: str, default="./data/corpora"

> --corpora_processed: str, default="./data/corpora_processed"

> --combine_files_as: str, default=None

## Model Training
```
python -m ngram --action=train
```

> --model_files: str, default="./data/model_files"

> --model_name: str, default="model"

> --read_from: str, default=None

> --orders: List[int], default=[1,2,3,4]

> --include_sentence_boundaries: bool, default=False

> --min_counts: List[int], default=None

## Stimuli Analysis
```
python -m ngram --action=analyze
```

> --model_file: str

> --stimuli_file: str

> --columns_for_analysis: List[str], default=["high_item", "low_item"]

> --min_counts: List[int], default=[0]

> --chop_percent: float, default=0.0

## Stimuli Construction
```
python -m ngram --action=construct
```
> --model_file: str

> --stimuli_file: str

> --n_candidates: int, default=None

> --length

> --max_per_prefix: int, default=None

> --min_candidate_fpm: float, default=0.0

> --min_counts: List[int], default=[0]

> --chop_percent: float, default=0.0