## Initialization

```
ngram.model.Model(model_file, read_only=False, autosave=False) -> Model
```

Class for the N-gram model. Used to extract and work with N-grams from a corpus.

> model_file: Union[str, Path], REQUIRED

The file to load the model from. Provide a new filename to create a new model.

> read_only: bool, default=False

Will prevent usage of any methods that modify the model file.

> autosave: bool, default=False 

Will automatically resave the model file upon object deletion.

## Methods

```
load_into_memory() -> None
```
Loads the entire model file into memory. This can take a while and use a lot of memory, but it is much faster to call various methods on the model. If the model is not loaded, only the json required to execute methods will be loaded, but they will be reloaded each time the method is called. Some methods will automatically load the full model.

***

```
save(model_file=None) -> None
```
Saves the model in a json file. This method loads the full model into memory.

> model_file: Union[str, Path], default=None

The file to save the model to. If left empty, will save to the location provided at model initialization. 

***

```
read_from(location, orders=None, include_sentence_boundaries=False, disable_tqdm=True)
```
Trains the model on new corpora. This method loads the full model into memory.

> location: Union[str, Path], REQUIRED

A file or a folder of files (may be nested) that contain preprocessed text to train on. Each sentence should be a separate line.

> orders: List[int], default=None

The ngram orders to train. If left empty, will use the orders currently in the model. Will throw an error if there are no orders to use.

> include_sentence_boundaries: bool, default=False

If true, will add sentence beginning and ending tokens (\<S> and \</S>) to each line.

> disable_tqdm: bool, default=True

Disables the loading progress bar.

***

```
prune(min_counts) -> None
```

Prunes the model according to minimum counts for each order. Combines the pruned token counts into an unknown (\<UNK>) token. This method loads the full model into memory.

> min_counts: List[int], REQUIRED

Minimum counts for each order, as indicated by index (first value is for N=1 and so forth, following KenLM). The last value is used for any higher orders. The value is inclusive, so using 1 would still keep all tokens.

***

```
orders() -> List[int]
```
Returns the orders currently present in the model.

***

```
iterate_ngrams(order, mode="standard", seed=None, with_counts=False) -> Union[Iterator[Tuple[NGram, int]], Iterator[NGram]]
```
Returns an iterator over the ngrams in the model of a given order.

> order: int, REQUIRED

The order to get ngrams for.

> mode: str, default="standard"

The method by which to iterate the ngrams. "standard" is the quickest and returns the ngrams in arbitrary order. "greedy_ascend" and "greedy_descend" use a depth-first approach that orders the tokens by count at each step. "ascend" and "descend" yield fully-sorted ngrams, but require loading all ngrams before returning the iterator. "greedy_shuffle" and "shuffle" randomize the token order, analogously to the sorted versions.

> seed: int, default=None

Sets the seed for randomness when using "greedy_shuffle" or "shuffle" for the mode.

> with_counts: bool, default=False

Yields tuples of ngram and count instead of simply the ngram.

***

```
get_order_count(order) -> int
```

Returns the number of ngrams in the model for a given order.

> order: int, REQUIRED

The order to use.

***

```
get_count(ngram) -> int
```
Returns the absolute count of an ngram.

> ngram: NGram, REQUIRED

The ngram to obtain the count for.

***

```
get_frequency(ngram) -> float
```
Returns the relative frequency of an ngram. This is the count divided by the order count.

> ngram: NGram, REQUIRED

The ngram to obtain the frequency for.

***

```
get_fpm(ngram) -> float
```
Returns the frequency per million of an ngram. This is simply the frequency multiplied by 1_000_000.

> ngram: NGram, REQUIRED

The ngram to obtain the frequency per million for.

***

```
get_logprob(ngram) -> float
```
Returns the log probability of an ngram. This is simply the frequency in log10.

> ngram: NGram, REQUIRED

The ngram to obtain the log probability for.

***

```
conditional_distribution(ngram, order) -> Dict[str, float]
```
Returns a mapping from tokens to conditional probabilities, calculated using the provided order. If the order is 3, then the last 2 tokens in the ngram would be used to predict the next token.

> ngram: NGram, REQUIRED

The ngram of preceding text.

> order: int, REQUIRED

The order to use for computing probabilities.

***

```
conditional_probability(ngram, order) -> Dict[str, float]
```
Returns the conditional probability of the final token in the ngram, calculated using the provided order. If the order is 2, then the last token in the ngram would be predicted using the second to last token.

> ngram: NGram, REQUIRED

The ngram of text, both context and item to predict.

> order: int, REQUIRED

The order to use for computing probabilities.

***

```
conditional_probability_with_backoff(ngram) -> Tuple[float, int, bool]
```
Returns the conditional probability of the final token in the ngram (calculated using the longest order possible), the order used, and whether the final token is out of vocabulary. If the token is out of vocabulary, this will return the conditional probability for the \<UNK> token.

> ngram: NGram, REQUIRED

The ngram of text, both context and item to predict. 

***

```
logprobs_per_token(ngram) -> List[Tuple[str, float, int, bool]]
```
For each token in the ngram, returns a tuple of the token, its log probability (computed from conditional_probability_with_backoff), the order used, and whether the token is out of vocabulary.

> ngram: NGram, REQUIRED

The ngram of text.

***

```
estimate_logprob(ngram, alpha=0.4, omit_unk=False) -> float
```
Estimates the log probability of the full ngram using logprobs_per_token with stupid backoff.

> ngram: NGram, REQUIRED

The ngram of text.

> alpha: float, default=0.4

The discount factor for using lower orders. The default value of 0.4 comes from the original Google paper (Brants et al., 2007).

> omit_unk: bool, default=False

Whether to omit the log-probability associated with an \<UNK> token. If true, the token will have prob=1 and logprob=0. If false, and the model does not have any \<UNK> tokens, then the token will have prob=0 and logprob=-inf.

***

```
extend(ngram, tokens_to_add, allow_eos=False, order=None, flexible_order=True, min_prob=0.0, max_prob=1.0, mode="sample", seed=None) -> NGram
```
Extends an ngram by greedily adding tokens from the conditional distribution.

> ngram: NGram, REQUIRED

The initial ngram to extend, may be empty.

> tokens_to_add: int, REQUIRED

The number of tokens to add to the initial ngram.

> allow_eos: bool, default=False

If true, will allow the model to sample end of sentence tokens (if in the model) and return prematurely.

> order: int, default=None

The order to use for the conditional distribution. If none, will use the largest in the model that does not exceed the length of the current ngram plus one (for the new token).

> flexible_order: bool, default=True

Determines the behavior when the conditional distribution contains no next tokens. If true, will progressively try lower orders in the model. If false, will stop and return \<FILLER> for the remaining tokens to add.

> min_prob: float, default=0.0

Will only consider tokens with conditional probability above or equal to this value.

> max_prob: float, default=1.0

Will only consider tokens with conditional probability below or equal to this value.

> mode: str, default="sample"

Method for selecting next tokens. If "sample", will sample tokens according to their probabilities. If "minimize" or "maximize", will deterministically select the lowest or highest probability token.

> seed: int, default=None

Seed for the random sampling. Only relevant if mode="sample".

***

```
generate(max_tokens, from_bos=False, seed=None) -> NGram
```
Samples a full ngram/sentence greedily using the conditional distribution until max_tokens is reached or and end of sentence token is drawn.

> max_tokens: int, REQUIRED

The maximum number of tokens to generate.

> from_bos: bool, default=False

Whether to start generating from the beginning of sentence token. Will throw an error if the model has not been trained with sentence boundaries.

> seed: int, default=None

The seed for the random sampling.

***

```
get_percentiles(orders, min_counts=None, chop_percent=0.0, num=400) -> Dict[int, Tuple[np.ndarray, np.ndarray]]
```
Returns a mapping from an order to the percentiles for ngram counts of that order. The percentiles are given as a tuple of pctile_vals (the counts corresponding to the percentiles) and pctiles (the actual percentiles from 1 to 100).

> orders: List[int], REQUIRED

The orders to retrieve percentiles for.

> min_counts: List[int], default=None

Only includes counts above the minimum for each order when computing the percentiles.

> chop_percent: float, default=0.0

Removes this percent of the least frequent ngrams before computing the percentiles. This is not as a decimal, so 5.0 corresponds to 5%.

> num: int, default=400

Divides the percentiles from 1 to 100 into this many intervals.

***

```
get_percentiles_of_pairwise_differences(orders, min_counts=None, chop_percent=0.0, num_bins=10_000) -> Dict[int, Tuple[np.ndarray, np.ndarray]]
```
Returns a mapping from an order to the percentiles for pairwise differences of ngram counts for that order. The percentiles are given as a tuple of pctile_vals (the count differences corresponding to the percentiles) and pctiles (the actual percentiles from 1 to 100). Given that computing pairwise differences is O(N^2) in the number of (unique) ngrams, this approach approximates the distribution by doing pairwise differences of histogram bins. Thus it is O(N^2) in the number of bins, which we set 10_000. The binning is done in log-space because the data is log-normal. 

> orders: List[int], REQUIRED

The orders to retrieve percentiles for.

> min_counts: List[int], default=None

Only includes ngrams with counts above the minimum for each order when computing the percentiles.

> chop_percent: float, default=0.0

Removes this percent of the least frequent ngrams before computing the percentiles. This is not as a decimal, so 5.0 corresponds to 5%.

> num_bins: int, default=10_000

The number of bins to use for the histogram approximation (see method description).

***

```
get_all_percentiles(orders, min_counts=None, chop_percent=0.0, num=400, num_bins=10_000) -> Tuple[Dict[int, Tuple[np.ndarray, np.ndarray]], Dict[int, Tuple[np.ndarray, np.ndarray]]]
```
Returns a tuple of the results from get_percentiles and get_percentiles_of_pairwise_differences. It is faster than calling the methods separately which results in repeated computation. See those methods for more details.

> orders: List[int], REQUIRED

The orders to retrieve percentiles for.

> min_counts: List[int], default=None

Only includes ngrams with counts above the minimum for each order when computing the percentiles.

> chop_percent: float, default=0.0

Removes this percent of the least frequent ngrams before computing the percentiles. This is not as a decimal, so 5.0 corresponds to 5%.

> num: int, default=400

Divides the percentiles from 1 to 100 into this many intervals. Used only for the regular percentiles.

> num_bins: int, default=10_000

The number of bins to use for the histogram approximation (see method description). Used only for the percentiles of pairwise differences.

## Examples

Training a new model

```
from ngram.model import Model

model = Model("models/coca_model")
model.read_from("data/coca/", orders=[1,2,3,4])
model.prune([0, 2]) # remove all ngrams with only one occurrence except for unigrams
model.save()
```

Modifying an old model

```
from ngram.model import Model

model = Model("models/coca_model", read_only=True)
model.read_from("data/movies/")
model.save("models/coca_and_movies_model")
```

Using a model

```
from ngram.model import Model
from ngram.datatypes import NGram

model = Model("models/coca_model", read_only=True)
model.load_into_memory() # depending on how much you plan to do, but it's usually better to load

ngram = NGram(text="hello how are you")

# the following outputs are fabricated but consistent with each other

model.get_count(ngram)
>> 26

model.get_order_count(4)
>> 8603745

model.get_frequency(ngram)
>> 0.00000302193986456

model.get_fpm(ngram)
>> 3.02193986456

model.conditional_distribution(ngram)
>> {"today": 0.4, "this": 0.25, "doing": 0.3, "<UNK>": 0.05}

model.conditional_distribution(ngram[:-1])
>> {"you": 0.6, "they": 0.1, "we": 0.15, "the": 0.13, "<UNK>": 0.02}

model.conditional_probability(ngram, order=4)
>> 0.6

model.conditional_probability_with_backoff(ngram)
>> (0.6, 4, False)
```