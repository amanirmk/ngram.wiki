## Initialization

```
ngram.datatypes.NGram(text=None, tokens=None, last_n=0) -> NGram
```

Datatype for representing N-grams. Can be initialized with text or tokens but not both. The class behaves like a tuple of tokens, supporting slicing and similar methods.

> text: Optional[str], default=None

Initializes the N-gram tokens from a string of text. The text will be automatically preprocessed beforehand.

> tokens: Optional[Iterable[str]], default=None

Initializes the N-gram with the provided tokens.

> last_n: int, default=0

Discards all but the last N tokens when initializing. N=0 keeps all tokens.

## Methods

```
text() -> str
```
Returns the (preprocessed) text.

***

```
tokens() -> Tuple[str, ...]
```
Returns the tokens as a tuple.

***

```
subgrams(order, partial=False) -> List[NGram]
```
Returns lower order N-gram subsequences.

> order: int, REQUIRED

The order to use.

> partial: bool, default=False

Whether to include incomplete N-grams leading up to the order.

***

```
to_query(order=None) -> str
```
Returns a string of the form `<order>.<token1>.<token2>...<tokenN>` which can be used to query the model's structure. This method is public but generally has no reason to be called by the user.

> order: Optional[int], default=None

The order to use. None will use the order of the N-gram.

## Examples

Initialization
```
from ngram.datatypes import NGram

ngram = NGram(text="How are you today?")

ngram2 = NGram(text="I'm good, how are you today?", last_n=4)

ngram3 = NGram(tokens=["how", "are", "you", "today"])

ngram == ngram2
>> True

ngram == ngram3
>> True
```

Retrieving full content
```
ngram.text()
>> "how are you today"

ngram.tokens()
>> ("how", "are", "you", "today")
```

Getting subgrams
```
ngram.subgrams(3)
>> [NGram("how are you"), NGram("are you today")]

ngram.subgrams(3, partial=True)
>> [NGram("how"), NGram("how are"), NGram("how are you"), NGram("are you today")]
```

Creating a query
```
ngram.to_query()
>> "4.how.are.you.today"

ngram.to_query(5)
>> "5.how.are.you.today"
```

Other functionality
```
len(ngram)
>> 4

"today" in ngram
>> True

prefix = ngram[:2]
prefix
>> ("how", "are")

prefix < ngram  # ngram starts with prefix
>> True
```