The FuzzyMatcher class performs fuzzy matching between two data sets, and is composed of several methods:

__init__(self, left_df, left_on, right_df, right_on): Initializes the FuzzyMatcher object with two data sets to be matched, along with the columns to match on in each dataset.

simple_match(self, lhs, rhs): Performs a simple fuzzy matching between two datasets based on the values in the specified columns.

deep_match(self, lhs, rhs, scorer=fuzz.token_set_ratio, max_matches=3) -> pd.D: Performs a more comprehensive fuzzy matching between two datasets using a scoring function, and returns a Pandas DataFrame with the matches.

deep_match_inmemory(self, lhs, rhs, scorer=fuzz.token_set_ratio, num_workers=-1): Performs a deep fuzzy matching in memory, and returns a list of matches.

make_scoring(self, rules: dict): Assigns scores to the matches based on specified rules, and returns a Pandas DataFrame with the matched values and their scores.

merge(self, deep=False, in_memory=False, num_workers=4, max_matches=3): Performs fuzzy matching between two datasets, either with simple_match() or deep_match(), and assigns scores with make_scoring(), returning the final matched and scored dataset.

The FuzzyMatcher class can be used to match data between two datasets that do not have a straightforward one-to-one correspondence, and to assign scores to the matches to aid in manual verification and filtering.