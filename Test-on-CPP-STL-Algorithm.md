```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <set>
#include <iterator>
#include <algorithm>
#include <unordered_map>
#include <map>
#include <numeric>
#include <iterator>
#include <functional>


using std::cout;
using std::endl;
using std::vector;
using std::queue;
using std::string;
using std::max;
using std::min;
using std::unordered_map;
using std::map;


class Printout {
public:
	void operator() (int i) {
		cout << i << "\t";
	}
};

int main() {

	vector<int> s = { 1, 2, 3 };

	cout << "====================" << endl;
	cout << " : for_each" << endl;
	for_each(s.begin(), s.end(), [](int i) { cout << i << endl; });
	for_each(s.begin(), s.end(), Printout());

	cout << "=====================" << endl;
	cout << " : accumulate" << endl;
	int sum = std::accumulate(s.begin(), s.end(), 0, [](int sum, int a) -> int { return sum + a; });
	cout << sum << endl;

	cout << "=====================" << endl;
	cout << " : transform" << endl;
	vector<int> t;
	std::transform(s.begin(), s.end(), back_inserter(t), [](int i) -> int { return i + 1; });
	for_each(t.begin(), t.end(), Printout());

	cout << "======================" << endl;
	cout << " : any_of\tall_of\t\tnone_of" << endl;
	cout << std::any_of(s.begin(), s.end(), [](int i) -> bool { return i == 1; }) << endl;
	cout << std::all_of(s.begin(), s.end(), [](int i) { return i == 1; }) << endl;
	cout << std::none_of(s.begin(), s.end(), [](int i) -> bool { return i == 1; }) << endl;

	cout << "======================" << endl;
	cout << " : remove_if" << endl;
	s.erase(std::remove_if(s.begin(), s.end(), [](int i) -> bool { return i == 3; }), s.end());
	for_each(s.begin(), s.end(), Printout());

	cout << "======================" << endl;
	cout << " : adjacent_find" << endl;
	vector<int> v{ 1, 2, 3, 4 };
	vector<int>::iterator it = adjacent_find(v.begin(), v.end(), std::greater<int>());
	if (it == v.end())
		cout << "Vector is sorted" << endl;
	else
		cout << "Vector not sorted, value " << *(it + 1)
		<< ", at position " << it - v.begin() + 1 << endl;

	cout << "=====================" << endl;

	cout << "======================" << endl;
	cout << " : partial_sort" << endl;
	vector<int> tmp = { 5, 7, 4, 2, 8, 6, 1, 9, 0, 3 };
	std::partial_sort(tmp.begin(), tmp.begin() + 3, tmp.end());
	for_each(tmp.begin(), tmp.end(), Printout());

	cout << "======================" << endl;
	cout << " : nth_element" << endl;
	tmp = { 5, 7, 4, 2, 8, 6, 1, 9, 0, 3 };
	std::nth_element(tmp.begin(), tmp.begin() + 2, tmp.end());
	std::sort(tmp.begin(), tmp.begin() + 3, std::less<int>());
	for_each(tmp.begin(), tmp.end(), Printout());
        
        
	cout << "======================" << endl;
	cout << " : partition" << endl;
	v = { 12, 89, 31, 18, 7 };
	vector<int> smaller;
	vector<int> larger;
	vector<int>::iterator part_it = partition(v.begin(), v.end(),
		[](const int i) { return i < 50; });
	cout << *part_it << endl;

	cout << "======================" << endl;
	cout << " : partition_copy" << endl;
	partition_copy(v.begin(), v.end(), back_inserter(smaller), back_inserter(larger), [](const int i) { return i < 50; });
	for_each(smaller.begin(), smaller.end(), Printout()); cout << endl;
	for_each(larger.begin(), larger.end(), Printout()); cout << endl;
	return 0;
}
```