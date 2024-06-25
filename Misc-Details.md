## Preprocessing

All of the text is run through the following four steps before being fed to the model. All preprocessing steps are detailed in `ngram/processing.py` and are called from the function at the bottom of the file. Methods were designed with the following corpora in mind: [COCA (Spoken subset)](https://www.english-corpora.org//coca/help/spoken.asp), [Cornell Movies](https://www.cs.cornell.edu/~cristian/Cornell_Movie-Dialogs_Corpus.html), [Movies](https://www.english-corpora.org/movies/), [TV](https://www.english-corpora.org/tv/), and [SOAP](https://www.english-corpora.org/soap/).

1. `augment_lines`: This step does the heavy lifting to remove junk from the original corpora.
    1. Removes metadata, hyphens from words (”well-known” → “wellknown”), text in brackets/parentheses, double-quotes, spaces before punctuation, spaces between contractions (”do n’t” → “don’t”), spaces between colloquial contractions (”wan na” → “wanna”), and spaces between times ("7: 30” → “7:30”).
    2. Replaces unicode quotes with ascii quotes, “.!” with “!”, and multiple spaces with a single space.
2. `split_lines`: This step separates continuous text into separate lines.
    1. Splits on line endings “.!?” and line separations “;:-”.
3. `filter_and_fix_lines`: This step does post-processing on individual lines.
    1. Filters out lines that do not start with a letter, contain unsafe characters (not utf-8 letters, digits, or standard punctuation), have more than four consecutive punctuation, are not between 5 and 50 words, or start with a contraction (ie “n’t”).
    2. Removes ‘Voice-over’ (annotation in Cornell Movies), any lingering separation symbols, and bordering whitespace.
    3. Adds a period to lines that do not already end with punctuation.
4. `process_text`: This step is the final preparation for the model, and is identical to the model’s tokenizer preprocessing. One would not run this step if simply preprocessing text for a different model. Some of the processing is redundant as this is sometimes applied to arbitrary text.
    1. Lowercases text.
    2. Removes hyphens from words, punctuation, spaces between contractions, and spaces between colloquial contractions.
    3. Replaces multiple spaces with a single space.

## Analysis columns
For all: \<class> $\in$ {high, low} and \<k> $\in$ {1, 2, 3, 4} (assuming default orders. If given custom orders, will use all provided and treat the maximum like how k=4 is described below).

### Analyzing stimulus pairs
- `<class>_item`: The string of the ngram that has higher/lower 4-gram frequency.
- `tokenized_<class>_item`: The tokenized version of the item (identical when constructed).
- `<class>_item_count_<k>`: The count of the final k-gram for the item.
- `<class>_item_fpm_<k>`: The frequency per million of the final k-gram for the item.
- `<class>_item_conditional_probability_<k>`: The probability of the final word given the previous k-1 words.
- `<class>_item_percentile_<k>`: The percentile of the final k-gram’s frequency within the distribution of all k-grams in the model. The distribution is typically truncated in some way; for the present data, it only includes counts from the 75% most frequent k-grams. Given as integer (100 = 100%).
- `percentile_of_difference_<k>`: The percentile of the difference in frequency between the high and low items’ final k-grams. Computed using an approximated distribution of all pairwise differences for k-grams in the model. Distribution of counts to use is truncated identically to the above. Given as integer (100 = 100th percentile).
- `ngram_oov_<k>`: Whether the final k-gram for either item is out of the model’s vocabulary (always false when constructed).
- `d_<k>`: The absolute difference in frequency between the high and low items’ final k-grams.
- `r_<k>`: The absolute difference in log frequency between the high and low items’ final k-grams.
- `p_<k>`: The percentile of the difference in frequency between the high and low items’ final k-grams. Computed using the distribution of all candidate pairs (in this case, 123,828). Given as decimal (1 = 100th percentile).
- `r_score_hard`: The difference in r_\<k> between the 4-gram and the highest of the subgrams.
- `p_score_hard`: The difference in p_\<k> between the 4-gram and the highest of the subgrams.
- `goodness`: A way of scoring candidates beyond the filtering (note, filtering first is often important for goodness to be meaningful). Presently: p_4 * (1 - p_3) * (1 - p_2) * (1 - p_1) * r_score_hard * p_score_hard * d_4
- `meets_thresholds`: Boolean which indicates the pair meets the following filtering criteria: d_1 ≤ 256, d_2 ≤ 64, d_3 ≤ 16, d_4 ≥ 4, r_score_hard > 0, p_score_hard > 0. This column is only provided when the model orders are [1,2,3,4], as the criteria was designed for this case. For constructing 4-word stimuli pairs, we recommend setting min_candidate_fpm=1, filtering for meets_thresholds, and sorting by goodness.

### Analyzing sentences
- `sentence`: The string of the ngram.
- `tokenized_sentence`: The tokenized version of the ngram.
- `estimated_logprob`: The estimated log probability of the full sentence, computed using Model.estimate_logprob().
- `logprob_per_token`: A list of tuples. For each token in the ngram, provides a tuple of the token, its log probability, the order used, and whether the token is out of vocabulary. Computed using Model.logprobs_per_token().
- `count_<k>`: A list of ints. Provides the absolute count for each subgram of order k.
- `fpm_<k>`: A list of floats. Provides the relative frequency for each subgram of order k.
- `percentile_<k>`: A list of floats. Provides the percentile of the frequency for each subgram of order k. Computed using Model.get_percentiles().
- `avg_percentile_<k>`: The average of percentile_\<k>.
- `any_oov_<k>`: Boolean indicating whether any of the order k subgrams are out of vocabulary.

## Model structure
The model is simply a JSON file containing a prefix tree (trie). The first level contains the order of the ngram, while subsequent levels correspond to tokens. Each node contains the absolute count of the subgram, under "COUNT". The model is un-smoothed and directly reflects the raw statistics of the corpora. If the model has pruning or sentence boundaries, there will be special tokens \<S>, \</S>, and \<UNK>, for the start of sentence, end of sentence, and unknown tokens respectively.

This structure means that the number of 4-grams is located at `4.COUNT`, and the number of occurrences of "how are you doing" is located at `4.how.are.you.doing.COUNT`. Note that `3.how.are.you.COUNT` is the total number of "how are you" occurrences, while `4.how.are.you.COUNT` is the number of 4-grams that begin with "how are you". These are generally different values. The latter is useful for relative probabilities, for example: The probability $P(\text{doing}\ |\ \text{how are you})$ is given by `4.how.are.you.doing.COUNT / 4.how.are.you.COUNT`.