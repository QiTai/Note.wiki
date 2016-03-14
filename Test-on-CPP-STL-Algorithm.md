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

#include <iostream>
#include <vector>
#include <map>
#include <unordered_map>
#include <algorithm>
#include <iterator>
#include <string>


using std::vector;
using std::endl;
using std::cout;
using std::unordered_map;
using std::search_n;


int main() {
	vector<int> n;
	cout << "==============================" << endl;
	cout << " : fill_n " << endl;
	std::fill_n(back_inserter(n), 5, 1);
	std::for_each(n.begin(), n.end(), [](int i) { cout << i << "\t"; });
	cout << endl;

	n.push_back(1);
	n.push_back(2);
	n.push_back(3);
	n.push_back(4);
	n.push_back(4);
	n.push_back(4);
	n.push_back(4);
	n.push_back(5);
	n.push_back(6);
	vector<int>::iterator it = search_n(n.begin(), n.end(), 4, 4);
	cout << "==============================" << endl;
	cout << " : search_n " << endl;
	cout << (it == n.end()) << endl;
	cout << "==============================" << endl;
	cout << " : binary_search " << endl;
	cout << (std::binary_search(n.begin(), n.end(), 4)) << endl;
	cout << "==============================" << endl;
	cout << " : lower_bound " << endl;
	cout << *(std::lower_bound(n.begin(), n.end(), 4)) << endl;
	cout << "==============================" << endl;
	cout << " : upper_bound " << endl;
	cout << *(std::upper_bound(n.begin(), n.end(), 4)) << endl;
	cout << "==============================" << endl;
	cout << " : equal_range " << endl;
	cout << *(std::equal_range(n.begin(), n.end(), 4).first) << " \t " << *(std::equal_range(n.begin(), n.end(), 4).second) << endl;

	vector<int> m;
	m.push_back(11);
	m.push_back(12);
	m.push_back(13);
	m.push_back(14);
	m.push_back(14);
	m.push_back(14);
	m.push_back(14);
	m.push_back(15);
	m.push_back(16);
	m.push_back(17);
	cout << "==============================" << endl;
	cout << " : mismatch " << endl;
	cout << *(std::mismatch(n.begin(), n.end(), m.begin(), [](int a, int b) { return a == b; }).second) << endl;

	cout << "==============================" << endl;
	cout << " : merge " << endl;
	vector<int> s;
	std::merge(n.begin(), n.end(), m.begin(), m.end(), back_inserter(s));
	std::for_each(s.begin(), s.end(), [](int i) { cout << i << "\t"; });
	cout << endl;

	cout << "==============================" << endl;
	cout << " : inplace_merge " << endl;
	vector<int> t;
	t.push_back(1);
	t.push_back(5);
	t.push_back(7);
	t.push_back(2);
	t.push_back(3);
	t.push_back(4);
	cout << "before inplace_merge" << endl;
	std::for_each(t.begin(), t.end(), [](int i) { cout << i << "\t"; });
	cout << endl;
	std::inplace_merge(t.begin(), t.begin() + 3, t.end());
	cout << "after inplace_merge" << endl;
	std::for_each(t.begin(), t.end(), [](int i) { cout << i << "\t"; });
	cout << endl;

	cout << "==============================" << endl;
	cout << " : remove \t remove_if " << endl;
	std::string h ("hello world");
	std::remove(h.begin(), h.end(), 'o');
	cout << h << endl;
	std::remove_if(h.begin(), h.end(), [](char ch) { return ch == 'h'; });
	cout << h << endl;

	cout << "==============================" << endl;
	cout << " : unique " << endl;
	std::string l("boohiss");
	std::unique(l.begin(), l.end());
	cout << l << endl;

	cout << "==============================" << endl;
	cout << " : rotate " << endl;
	std::string k("hissboo");
	std::rotate(k.begin(), k.begin() + 4, k.end());
	cout << k << endl;

	cout << "==============================" << endl;
	cout << " : reverse " << endl;
	std::string q("hissboo");
	std::reverse(q.begin(), q.end());
	cout << q << endl;

	cout << "==============================" << endl;
	cout << " : random_shuffle " << endl;
	std::string r("how are you");
	cout << " before random_shuffle" << endl;
	cout << r << endl;
	std::random_shuffle(r.begin(), r.end());
	cout << " after random_shuffle" << endl;
	cout << r << endl;

	cout << "==============================" << endl;
	cout << " : next_permutation " << endl;
	std::string tt("abcdefg");
	cout << " before permutation " << endl;
	cout << tt << endl;
	cout << " next permutation" << endl;
	std::next_permutation(tt.begin(), tt.end());
	cout << tt << endl;

	cout << " : prev_permutation " << endl;
	std::prev_permutation(tt.begin(), tt.end());
	cout << tt << endl;

	cout << "=============================" << endl;
	vector<int> aa;
	vector<int> bb;
	aa.push_back(1);
	aa.push_back(2);
	aa.push_back(5);
	bb.push_back(1);
	bb.push_back(2);
	bb.push_back(3);
	bb.push_back(4);
	cout << " before any set operation " << endl;
	cout << " aa : \t";
	std::for_each(aa.begin(), aa.end(), [](int i) { cout << i << "\t"; });
	cout << endl;
	cout << " bb : \t";
	std::for_each(bb.begin(), bb.end(), [](int i) { cout << i << "\t"; });
	cout << endl;

	cout << " : includes " << endl;
	cout << std::includes(bb.begin(), bb.end(), aa.begin(), aa.end()) << endl;
	cout << " : set_union " << endl;
	vector<int> uu;
	std::set_union(aa.begin(), aa.end(), bb.begin(), bb.end(), back_inserter(uu));
	std::for_each(uu.begin(), uu.end(), [](int i) { cout << i << "\t"; }); 
	cout << endl;
	cout << " : set_intersection " << endl;
	uu.clear();
	std::set_intersection(aa.begin(), aa.end(), bb.begin(), bb.end(), back_inserter(uu));
	std::for_each(uu.begin(), uu.end(), [](int i) { cout << i << "\t"; });
	cout << endl;
	cout << " : set_difference " << endl;
	uu.clear();
	std::set_difference(aa.begin(), aa.end(), bb.begin(), bb.end(), back_inserter(uu));
	std::for_each(uu.begin(), uu.end(), [](int i) { cout << i << "\t"; });
	cout << endl;
	cout << " : set_symmetric_difference " << endl;
	uu.clear();
	std::set_symmetric_difference(aa.begin(), aa.end(), bb.begin(), bb.end(), back_inserter(uu));
	std::for_each(uu.begin(), uu.end(), [](int i) { cout << i << "\t"; });
	cout << endl;

	cout << "=============================" << endl;
	cout << " : max_element " << endl;	
	cout << *(max_element(bb.begin(), bb.end())) << endl;
	cout << " : min_element " << endl;
	cout << *(min_element(bb.begin(), bb.end())) << endl;

	cout << "=============================" << endl;
	cout << " : lexicographical_compare " << endl;
}  