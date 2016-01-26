### Classes of STL algorithms
+ Non-modifying sequence operations
+ Mutating sequence operations
+ Sorting and related operation
+ General C algorithm
+ General numeric operations

### Non-modifying sequence operations
+ Do not modify the input sequence
+ Do not emit a result sequence
+ Algorithm will not cause side-effects in input sequence
+ Function object, if present, may cause side effects by modifying itself, the sequence(in  certain cases, e.g. for_each), or its environment.

```cpp
all_of	any_of	none_of
for_each
find find_if find_if_not find_end find_first_of adjacent_find
count count_if 
mismatch 
equal
is_permutation
search search_n 
```

### Mutating sequence operations
+ Do not modify the input sequence, except in situations when output overlaps input, resulting in modification inplace(e.g. `transform`)
+ Emit an output sequence of results
+ Output sequence may potentially overlap input sequnence for certain algorithms(e.g. `transform`).Others(e.g. `copy`) explicitly disallow overlap/in-place
+ Algorithm will explicitly cause side-effects in output sequene.
+ Function object, if present, may cause side-effects by modifying itself or its environment. Function object should not modify the input or output sequences.

```cpp
copy copy_n copy_if copy_backward
move move_backward
swap_ranges iter_swap
transform 
replace replace_if replace_copy replace_copy_if 
fill fill_n
generate generate_n
remove remove_if remove_copy remove_copy_if
unique unique_copy
reverse reverse_copy
rotate rotate_copy 
shuffle random_shuffle
partition is_partitioned stable_partition partition_copy partition_point
```

### Sorting and related operations
+ A mix of non-modifying and mutating operation
+ Mutating operations modify sequences in place(e.g.  `sort, make_shape`), or emit ouput to an output sequence (e.g. `merge, partial_sort_copy`)
+ Default compare function is `operator<`
+ Explicit compare function object, if supplied, must not modify the sequence or itrations.
+ sorting
```cpp
sorting sort stable_sort partial_sort partial_sort_copy
```
+ `nth_element`
+ binary search
```cpp
lower_bound upper_bound equal_range binary_search
```
+ merge
```cpp
merge inplace_merge
```
+ set operations on sorted structures
```cpp
includes set_union set_intersection set_difference set_dynamic_difference
```
+ heap operations
```cpp
push_heap pop_heap make_heap sort_heap
```
+ minimum and maximum
```cpp
min max minmax max_element minmax_element	
```
+ lexicographical comparisons
```cpp
lexicographical_compare
```
+ permutation generators
```cpp
next_permutation prev_permutation
```

### general numeric operations
+ Library of algorithms for doing numeric operations
+ Consist of components for complex number types, random number generation, numeric(n-at-a-time) arrays, generalized numeric algorithms, and facilities included from the ISO C library.
```cpp
accumulate inner_product partial_sum adjacent_difference itoa
```

### C library algorithms
+ just for completness
+ In general, there is nothing these can do that you can't do better with the modern algorithms previously mentioned.
```cpp
bsearch qsort
```

### `for_each` and `transform`
+ Generate a single hash for all strings in a vector
```cpp
struct HashString {
	void operator() (const string& s) {
		hash = accumulate(s.begin(), s.end(), hash, hash_char);
	}
	uint32_t hash = 0;
};
template<typename Cont>
uint32 hash_all_strings(const Cont& v) {
	const auto hasher = for_each(v.begin(), v.end(), HashString());
	return hasher.hash;
}

void test_for_each_hash() {
	vector<string> v{ "one", "two", "three", "four", "five" };
	uint32_t hash = hash_all_string(v);
	cout << "Hash: " << hash << dec << endl;
}

uint32_t rotl(uint32_t value, unsigned int count) {
	const uint32_t mask = (CHAR_BIT * sizeof(value) - 1);
	count &= make;
	return (value << count) | 
		   (value >> ((-count) & make));
}

uint32_t hash_char(uint32_t hash, char c) {
	hash = rotl(hash, c);  //circular rotate left
	hash ^= c;
	return hash;
}
```

+ Generate hash for each string in a vector
```cpp
uint32_t hash_string(const string& s) {
	return accumulate(s.begin(), s.end(), 0, hash_char);
}

template<typename Cont>
vector<uint32_t> hash_each_string(const Cont& v) {
	vector<uint32_t> res;
	transform(v.begin(), v.end(), back_inserter(res), hash_string);
	return res;
}

void test_transform_hash() {
	vector<string> v{ "one", "two", "three", "four", "five" };
	auto res = hash_each_string(v);
	cout << "Hashes: ";
	for_each(res.begin(), res.end(), [](unit32_n rh) { cout << rh << " "; } );
	cout << endl;
```

### `any_of`, `all_of`, and `none_of`
+ Apply a function object to a sequence
+ Determine whether any, all, or none of the elements in the sequnence are ture as determined by the function object
+ May return before evaluating all elements in sequence if outcome is determined early. 

+ validate http headers
```cpp
static const regex
	reHeader("([A-Za-z0-9!#$%&'*+.^_`|~-]+):*(.+) *");

inline bool 
headers_valid(const vector<string>& headers) {
	return all_of(headers.begin(), headers.end(), 
		[](const auto& header) -> bool {
			smatch matches;
			return regex_match(header, matches, reHeader);
		}
	};
}
```

+http header search
```cpp
inline bool
header_search(const vector<string>& headers, const string& find_header, const string& find_value) {
	return any_of(headers.begin(), headers.end(),   [&find_header, &find_value](const auto& header) -> bool {
	const regex reHeader(
		"(" + find_header + "): *(" + find_value + ") *", regex::icase);
		smatch matches;
		return regex_match(header, matches, reHeader);
	}
};
```

### adjacent_find
+`adjacent_find` searches for adjacent items(pairs of elements next to each other) in a sequence that meet a certain condition
+ Returns an iteratio to the first of the pair of elements meeting the condition
+ The default condition is equality (i.e. find two adjacent items that are equal)
+ A custom comparator may be provided to look for other adjacent conditions.

+ simple `is_sorted` implementation
```cpp
vecInt_t v { 1, 2, 3, 4 };
vecInt_t::iterator it = adjacent_find(v.begin(), v.end(), greater<int>());
if (it != v.end())
	cout << "Vector is sorted" << endl;
else
	cout << "Vector not sorted, value " << *(it + 1)
		 << ", at position " << it - v.begin() + 1 << endl;
```

+ test for sequence deviation
```cpp
template<typename Cont>
typename Cont::const_iterator checkDeviation(const Cont& cont, double allowed_dev) {
	return adjecent_find(cont.begin(), cont.end(),
		[allowed_dev](const typename Cont::value_type& v1, 
					  const typename Cont::value_type& v2) {
			auto limit = v1 * allowed_dev;
			return (v2 > v1 + limit) || 
			       (v2 < v1 - limit);
		});
```

### `remove_if` (with `erase`)
+ Scott Meyers, "Effective STL", item 9 and 32
```cpp
struct Foo {
	bool expired;
};
vector<Foo> v;
v.erase( 
	remove_if(v.begin(), v.end(), 
		      [](const Foo& foo) { return foo.expired; });
	v.end());
```
