```cpp
#include <iostream>
#include <vector>
#include <iterator>
#include <algorithm>
#include <numeric>
#include <functional>
#include <string>

class Printout {
public:
	void operator() (int i) {
		std::cout << i << "\t";
	}
};

int main() {

	std::vector<int> s = { 1, 2, 3 };

	std::cout << "====================" << std::endl;
	std::cout << " : for_each" << std::endl;
	for_each(s.begin(), s.end(), [](int i) { std::cout << i << std::endl; });
	for_each(s.begin(), s.end(), Printout());
	std::cout << std::endl;

	std::cout << "=====================" << std::endl;
	std::cout << " : accumulate" << std::endl;
	int sum = std::accumulate(s.begin(), s.end(), 0, [](int sum, int a) -> int { return sum + a; });
	std::cout << sum << std::endl;

	std::cout << "=====================" << std::endl;
	std::cout << " : transform" << std::endl;
	std::vector<int> t;
	std::transform(s.begin(), s.end(), back_inserter(t), [](int i) -> int { return i + 1; });
	for_each(t.begin(), t.end(), Printout());
	std::cout << std::endl;

	std::cout << "======================" << std::endl;
	std::cout << " : any_of \t all_of \t none_of" << std::endl;
	std::cout << std::any_of(s.begin(), s.end(), [](int i) -> bool { return i == 1; }) << std::endl;
	std::cout << std::all_of(s.begin(), s.end(), [](int i) { return i == 1; }) << std::endl;
	std::cout << std::none_of(s.begin(), s.end(), [](int i) -> bool { return i == 1; }) << std::endl;

	std::cout << "======================" << std::endl;
	std::cout << " : remove_if" << std::endl;
	s.erase(std::remove_if(s.begin(), s.end(), [](int i) -> bool { return i == 3; }), s.end());
	for_each(s.begin(), s.end(), Printout());
	std::cout << std::endl;

	std::cout << "======================" << std::endl;
	std::cout << " : adjacent_find" << std::endl;
	std::vector<int> v{ 1, 2, 3, 4 };
	std::vector<int>::iterator it = adjacent_find(v.begin(), v.end(), std::greater<int>());
	if (it == v.end())
		std::cout << "std::vector is sorted" << std::endl;
	else
		std::cout << "std::vector not sorted, value " << *(it + 1)
		<< ", at position " << it - v.begin() + 1 << std::endl;

	std::cout << "=====================" << std::endl;

	std::cout << "======================" << std::endl;
	std::cout << " : partial_sort" << std::endl;
	std::vector<int> tmp = { 5, 7, 4, 2, 8, 6, 1, 9, 0, 3 };
	std::partial_sort(tmp.begin(), tmp.begin() + 3, tmp.end());
	for_each(tmp.begin(), tmp.end(), Printout());

	std::cout << "======================" << std::endl;
	std::cout << " : nth_element" << std::endl;
	tmp = { 5, 7, 4, 2, 8, 6, 1, 9, 0, 3 };
	std::nth_element(tmp.begin(), tmp.begin() + 2, tmp.end());
	std::sort(tmp.begin(), tmp.begin() + 3, std::less<int>());
	for_each(tmp.begin(), tmp.end(), Printout());

	std::cout << "======================" << std::endl;
	std::cout << " : partition" << std::endl;
	v = { 12, 89, 31, 18, 7 };
	std::vector<int> smaller;
	std::vector<int> larger;
	std::vector<int>::iterator part_it = partition(v.begin(), v.end(),
		[](const int i) { return i < 50; });
	std::cout << *part_it << std::endl;

	std::cout << "======================" << std::endl;
	std::cout << " : partition_copy" << std::endl;
	partition_copy(v.begin(), v.end(), back_inserter(smaller), back_inserter(larger), [](const int i) { return i < 50; });
	for_each(smaller.begin(), smaller.end(), Printout()); std::cout << std::endl;
	for_each(larger.begin(), larger.end(), Printout()); std::cout << std::endl;

	std::vector<int> n;
	std::cout << "==============================" << std::endl;
	std::cout << " : fill_n " << std::endl;
	std::fill_n(back_inserter(n), 5, 1);
	std::for_each(n.begin(), n.end(), Printout());
	std::cout << std::endl;

	n = { 1, 2, 3, 4, 4, 4, 4, 5, 6 };
	it = search_n(n.begin(), n.end(), 4, 4);
	std::cout << "==============================" << std::endl;
	std::cout << " : search_n " << std::endl;
	std::cout << (it == n.end()) << std::endl;
	std::cout << "==============================" << std::endl;
	std::cout << " : binary_search " << std::endl;
	std::cout << (std::binary_search(n.begin(), n.end(), 4)) << std::endl;
	std::cout << "==============================" << std::endl;
	std::cout << " : lower_bound " << std::endl;
	std::cout << *(std::lower_bound(n.begin(), n.end(), 4)) << std::endl;
	std::cout << "==============================" << std::endl;
	std::cout << " : upper_bound " << std::endl;
	std::cout << *(std::upper_bound(n.begin(), n.end(), 4)) << std::endl;
	std::cout << "==============================" << std::endl;
	std::cout << " : equal_range " << std::endl;
	std::cout << *(std::equal_range(n.begin(), n.end(), 4).first) << " \t " << *(std::equal_range(n.begin(), n.end(), 4).second) << std::endl;

	std::vector<int> m{ 11, 12, 13, 14, 14, 14, 14, 15, 16, 17 };
	std::cout << "==============================" << std::endl;
	std::cout << " : mismatch " << std::endl;
	std::cout << *(std::mismatch(n.begin(), n.end(), m.begin(), [](int a, int b) { return a == b; }).second) << std::endl;

	std::cout << "==============================" << std::endl;
	std::cout << " : merge " << std::endl;
	std::vector<int> sss;
	std::merge(n.begin(), n.end(), m.begin(), m.end(), back_inserter(sss));
	std::for_each(sss.begin(), sss.end(), Printout());
	std::cout << std::endl;

	std::cout << "==============================" << std::endl;
	std::cout << " : inplace_merge " << std::endl;
	std::vector<int> tt{ 1, 5, 7, 2, 3, 4 };
	std::cout << "before inplace_merge" << std::endl;
	std::for_each(tt.begin(), tt.end(), Printout());
	std::cout << std::endl;
	std::inplace_merge(tt.begin(), tt.begin() + 3, tt.end());
	std::cout << "after inplace_merge" << std::endl;
	std::for_each(tt.begin(), tt.end(), Printout());
	std::cout << std::endl;

	std::cout << "==============================" << std::endl;
	std::cout << " : remove \t remove_if " << std::endl;
	std::string h("hello world");
	std::remove(h.begin(), h.end(), 'o');
	std::cout << h << std::endl;
	std::remove_if(h.begin(), h.end(), [](char ch) { return ch == 'h'; });
	std::cout << h << std::endl;

	std::cout << "==============================" << std::endl;
	std::cout << " : unique " << std::endl;
	std::string l("boohiss");
	std::unique(l.begin(), l.end());
	std::cout << l << std::endl;

	std::cout << "==============================" << std::endl;
	std::cout << " : rotate " << std::endl;
	std::string k("hissboo");
	std::rotate(k.begin(), k.begin() + 4, k.end());
	std::cout << k << std::endl;

	std::cout << "==============================" << std::endl;
	std::cout << " : reverse " << std::endl;
	std::string q("hissboo");
	std::reverse(q.begin(), q.end());
	std::cout << q << std::endl;

	std::cout << "==============================" << std::endl;
	std::cout << " : random_shuffle " << std::endl;
	std::string r("how are you");
	std::cout << " before random_shuffle" << std::endl;
	std::cout << r << std::endl;
	std::random_shuffle(r.begin(), r.end());
	std::cout << " after random_shuffle" << std::endl;
	std::cout << r << std::endl;

	std::cout << "==============================" << std::endl;
	std::cout << " : next_permutation " << std::endl;
	std::string ttt("abcdefg");
	std::cout << " before permutation " << std::endl;
	std::cout << ttt << std::endl;
	std::cout << " next permutation" << std::endl;
	std::next_permutation(ttt.begin(), ttt.end());
	std::cout << ttt << std::endl;

	std::cout << " : prev_permutation " << std::endl;
	std::prev_permutation(ttt.begin(), ttt.end());
	std::cout << ttt << std::endl;

	std::cout << "=============================" << std::endl;
	std::vector<int> aa{ 1, 2, 5 };
	std::vector<int> bb{ 1, 2, 3, 4 };
	std::cout << " before any set operation " << std::endl;
	std::cout << " aa : \t";
	std::for_each(aa.begin(), aa.end(), Printout());
	std::cout << std::endl;
	std::cout << " bb : \t";
	std::for_each(bb.begin(), bb.end(), Printout());
	std::cout << std::endl;

	std::cout << " : includes " << std::endl;
	std::cout << std::includes(bb.begin(), bb.end(), aa.begin(), aa.end()) << std::endl;
	std::cout << " : set_union " << std::endl;
	std::vector<int> uu;
	std::set_union(aa.begin(), aa.end(), bb.begin(), bb.end(), back_inserter(uu));
	std::for_each(uu.begin(), uu.end(), Printout());
	std::cout << std::endl;
	std::cout << " : set_intersection " << std::endl;
	uu.clear();
	std::set_intersection(aa.begin(), aa.end(), bb.begin(), bb.end(), back_inserter(uu));
	std::for_each(uu.begin(), uu.end(), Printout());
	std::cout << std::endl;
	std::cout << " : set_difference " << std::endl;
	uu.clear();
	std::set_difference(aa.begin(), aa.end(), bb.begin(), bb.end(), back_inserter(uu));
	std::for_each(uu.begin(), uu.end(), Printout());
	std::cout << std::endl;
	std::cout << " : set_symmetric_difference " << std::endl;
	uu.clear();
	std::set_symmetric_difference(aa.begin(), aa.end(), bb.begin(), bb.end(), back_inserter(uu));
	std::for_each(uu.begin(), uu.end(), Printout());
	std::cout << std::endl;

	std::cout << "=============================" << std::endl;
	std::cout << " : max_element " << std::endl;
	std::cout << *(max_element(bb.begin(), bb.end())) << std::endl;
	std::cout << " : min_element " << std::endl;
	std::cout << *(min_element(bb.begin(), bb.end())) << std::endl;

	std::cout << "=============================" << std::endl;
	std::cout << " : lexicographical_compare " << std::endl;
	std::string s2("lexicographical");
	std::string s1("lexico");
	std::cout << std::lexicographical_compare(s1.begin(), s1.end(), s2.begin(), s2.end()) << std::endl;

	return 0;
}
```
