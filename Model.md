## Initialization

```
ngram.model.Model(model_file, read_only=False, autosave=False) -> Model
```

Class for the N-gram model. Used to extract and work with N-grams from a corpus.

> model_file: Union[str, Path]

The file to load the model from. Provide a new filename to create a new model.

> read_only: bool, default=False

Will prevent usage of any methods that modify the model file.

> autosave: bool, default=False 

Will automatically resave the model file upon object deletion.

## Methods

```
load_into_memory() -> None
```

***

```
save(model_file=None) -> None
```

***

```
read_from(location, orders=None, include_sentence_boundaries=False, disable_tqdm=True)
```

***

```
prune(min_counts) -> None
```

***

```
orders() -> List[int]
```

***

```
iterate_ngrams(order, mode="standard", seed=None, with_counts=False) -> Union[Iterator[Tuple[NGram, int]], Iterator[NGram]]
```

***

```
get_order_count(order) -> int
```

***

```
get_count(ngram) -> int
```

***

```
get_frequency(ngram) -> float
```

***

```
get_fpm(ngram) -> float
```

***

```
get_logprob(ngram) -> float
```

***

```
conditional_distribution(ngram, order) -> Dict[str, float]
```

***

```
conditional_probability(ngram, order) -> Dict[str, float]
```

***

```
conditional_probability_with_backoff(ngram) -> Tuple[float, int, bool]
```

***

```
logprobs_per_token(ngram) -> List[Tuple[str, float, int, bool]]
```

***

```
estimate_logprob(ngram, alpha=0.4) -> float
```

***

```
generate(max_tokens, order=None, from_bos=False, seed=None) -> NGram
```

***

```
get_percentiles(orders, min_counts=None, chop_percent=0.0, num=400) -> Dict[int, Tuple[np.ndarray, np.ndarray]]
```

***

```
get_percentiles_of_pairwise_differences(orders, min_counts=None, chop_percent=0.0, num_bins=10_000) -> Dict[int, Tuple[np.ndarray, np.ndarray]]
```

***

```
get_all_percentiles(orders, min_counts=None, chop_percent=0.0, num=400, num_bins=10_000) -> Tuple[Dict[int, Tuple[np.ndarray, np.ndarray]], Dict[int, Tuple[np.ndarray, np.ndarray]]]
```


## Examples