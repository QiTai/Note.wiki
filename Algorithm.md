### QuickSort
```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using std::vector;
using std::cout;
using std::endl;
using std::for_each;

int partition(vector<int>& num, int p, int r) {
	int x = num[r];
	int i = p - 1;
	for (int j = p; j < r; j++) {
		if (num[j] <= x) {
			i = i + 1;
			// exchange num[i] and num[j];
			int tmp = num[i];
			num[i] = num[j];
			num[j] = tmp;
		}
	}
	// exchange num[i + 1] and num[r]
	int tmp = num[i + 1];
	num[i + 1] = num[r];
	num[r] = tmp;
	return i + 1;
}

void quickSort(vector<int>& num, int p, int r) {
	if (p < r) {
		int q = partition(num, p, r);
		quickSort(num, p, q - 1);
		quickSort(num, q + 1, r);
	}
}

int main() {
	vector<int> num{ 2, 3, 8, 4, 9, 10, 123, 1, 11 };
	quickSort(num, 0, num.size() - 1);
	for_each(num.begin(), num.end(), [](int i) { cout << i << endl; });
	return 0;
}
```