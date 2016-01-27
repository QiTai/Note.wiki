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

### Know your sorts
+ `sort`
	+ In some cases, may be more efficient than stable_sort, since equivalent items can be rearranged at sort's direction
	+ Sorts in place
+ `stable_sort`
	+ Order of equivalent items preserved
	+ Sorts in place
+ `partial_sort`
	+ There is no stable version of `partial_sort`
+ `partial_sort_copy`
	+ Sorts specified subset of an input sequence, emitting to an output sequence
```cpp
sort(v.begin(), v.end(), [](const Person& a, const Person& b) { return a.middle < b.middle; });
stable_sort(v.begin(), v.end(), [](const Person& a,const Person& b) { return a.first < b.first; });
```

### Know your `sorta-sorts`
+ `partition`
+ `stable_partition`
+ `partition_copy`
+ `nth_element`
```cpp
vector<int> v{ 12, 89, 31, 18, 7 };
vector<int>::iterator part_it = partition(v.begin(), v.end(),
	[](const int i) { return i < 50; });

partition_copy(v.begin(), v.end(), back_inserter(smaller), back_inserter(larger), [](const int i) { return i < 50; });
```

```cpp
vector<int> v{ 12, 2, 89, 78, 7, 72, 69 };
const size_t nth = v.size() / 2;
nth_element(v.begin(), v.begin() + nth, v.end());
```
### `partial_sort` vs. `nth_element + sort`
```cpp
partial_sort(vec.begin(), 
			 vec.begin() + 20,
			 vec.end(),
			 greater<int64_t>());
//-------------------------------
nth_element(vec.begin(), 
			vec.begin() + 20,
			vec.end(),
			greater<int64_t>());
sort(vec.begin(), vec.begin() + 20, greater<int64_t>());
```

### `rotate`
+ Moves elements specified in a source range to destination position, while moving displaced items to source position
+ Simple way to move one or more elements from one position in a container to another without using erase and insert
+ Technically, this is a left rotate
+ `rotate` moves element in the sequence in-place
+ Requires:
	+ [first, middle) and [middle, last) are valid ranges
	+ i.e. first <= middle <= last
```cpp
// not so good way
vector<int> v = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
vector<int>::iterator it = v.begin() + 2;
int i = *it;
v.erase(it);

vector<int>::iterator it2 = v.begin() + 6 - 1;
v.insert(it2, i);
// better way
vector<int>::iterator it = v.begin() + 2;
vector<int>::iterator it2 = v.begin() + 6;
rotate(it, it + 1, it2);
```

### `rotate` GCC's definition
+ Rotate the elements of the range `[first, last)` by `(middle - first)` positions so that the elements at middle is moved to first, the element at `middle + 1` is moved to `first + 1` and so on for each element in the range.
+ This effectively swaps the ranges `[first, middle)` and `[middle, last)`.



### `slide`(move range of elements to new position)
+ What if you wanted to implement an algorithm that would move a range to a point in either direction without worrying about iterator ordering?
+ For example, move a range of selected GUI items to a new position in a list.
+ When using `rotate`, it is important to get the order of iterators correct:
`first <= middle <= last`
+ Bonus: return a pair indicating destination range of relocated elements
+ Sean Parent, "C++ Seasoning"
```cpp
template <typename I> // I models RandomAccessIterators
auto slide(I f, I l, I p) -> pair<I, I> {
	if (p < f)
		return { p, rotate(p, f, l) };
	if (l < p) 
		return { rotate(f, l, p), p };
	return { f, l };
}
```
 
 ### `gather` (gather multiple elements around a point)
 + What if you wanted to implement an algorithm that would allow a scattered selection of elements to be gathered to a specific location?
 +  For example, move a range of scattered multi-thread GUI items to a new position in a list, gathered together.
 + How can you gather diverse elements to a single location without loops and special-casing code?
 + Bonus: return a pair indicating destination range of relocated elements. 

+ Break the problem into two pieces:
	+ The sequence before the destination position
	+ The sequence after the destination position
```cpp
template <typename I,	// models BiderectionalIterator
		  typename S>   // models UnaryPredicate
auto gather(I f, I l, I p, S s) -> pair<I, I> {
	return { stable_partition(f, p, notl(s)),
			 stable_partition(p, l, s) };
}
```

### `set_difference`
+ process configuration updates
+ Scenario: you store some configuration information in an ordered container
+ You receive updated configuration on a regular basis
+ You want to quickly determine what has changed: i.e. what new items have been added, and what items have been removed
```cpp
set<string> current { "one", "two", "three", "four", "five" };
set<string> update { "one", "three", "four", "six", "seven" };
vector<string> new_items, removed_items;
set_difference(current.begin(), current.end(), 
			   update.begin(), update.end(),
			   back_inserter(removed_items));
remove_config(remove_items);
set_difference(update.begin(), update.end(),
			   current.begin(), current.end(),
			   back_inserter(new_items));
add_config(new_items);			   
```

### Coming soon to a compiler near you
+ Parallel algorithm
+ Current experimental, proposed for a future release
+ In the `std::experimental::parallel` namespace
+ Have the same interfaces as standard algorithms
+ Controlled by use of parallelism `execution_policy`
+ See the Parallelism Technique Specification for more info

### https://f5.com/about-us/careers
### michaelv@codeache.net
### http://codeache.net


