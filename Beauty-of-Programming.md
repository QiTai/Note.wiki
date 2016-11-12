### 1 游戏之乐

#### 1.1 让CPU占有率曲线听指挥

```cpp
#include <Windows.h>
#include <stdlib.h>
#include <stdio.h>
#include <math.h>

const int SAMPLING_COUNT = 200;
const double PI = 3.141592635;
const int TOTAL_AMPLITUDE = 300;

int main() {

	DWORD busySpan[SAMPLING_COUNT];
	int amplitude = TOTAL_AMPLITUDE / 2;
	double radian = 0.0;
	double radianIncrement = 2.0 / (double)SAMPLING_COUNT;
	for (int i = 0; i < SAMPLING_COUNT; i++) {
		busySpan[i] = (DWORD)(amplitude + (sin(PI * radian) * amplitude));
		radian += radianIncrement;
		printf("%d\t%d\n", busySpan[i], TOTAL_AMPLITUDE - busySpan[i]);
	}

	DWORD startTime = 0;
	for (int j = 0;; j = (j + 1) % SAMPLING_COUNT) {
		startTime = GetTickCount();
		while ((GetTickCount() - startTime) <= busySpan[j])
			;
		Sleep(TOTAL_AMPLITUDE - busySpan[j]);
	}

	return 0;
}
```

#### 1.2 将帅问题
```cpp
// Way I
#include <stdio.h>

#define HALF_BITS_LENGTH 4   // 存储单元长度的一半
#define FULLMASK 255		 // 11111111
#define LMASK (FULLMASK << HALF_BITS_LENGTH)   // 11110000
#define RMASK (FULLMASK >> HALF_BITS_LENGTH)   // 00001111
#define RSET(b, n) (b = ((LMASK & b) | (n)))   // 将b右边设置为n
#define LSET(b, n) (b = ((RMASK & b) | ((n) << HALF_BITS_LENGTH)))   // 将b左边设置为n
#define RGET(b, n) (RMASK & b) //取b右边值
#define LGET(b, n) ((LMASK & b) >> HALF_BITS_LENGTH) //取b左边值
#define GRIDW 3 //帅移动范围的宽度

int main() {
	unsigned char b;
	for (LSET(b, 1); LGET(b) <= GRIDW * GRIDW; LSEG(b, (LGET(b) + 1)))
		for (RSET(b, 1); RGET(b) <= GRIDW * GRIDW; RSET(b, (RGET(b) + 1)))
			if (LGET(b) % GRIDW != RGET(b) % GRIDW)
				printf("A = %d, B = %d\n", LGET(b), RGET(b));
	return 0;
}

// Way II
#include <stdio.h>

int main() {
	char i = 81;
	while (i--) {
		if (i / 9 % 3 == i % 9 % 3)
			continue;
		printf("A = %d, B = %d\n", i / 9 + 1, i % 9 + 1);
	}

	return 0;
}

// way III
#include <stdio.h>

int main() {
	struct {
		unsigned char a : 4;
		unsigned char b : 4;
	} i;
	for (i.a = 1; i.a <= 9; i.a++) {
		for (i.b = 1; i.b <= 9; i.b++) {
			if (i.a % 3 != i.b % 3) {
				printf("A = %d, B = %d\n", i.a, i.b);
			}
		}
	}

	return 0;
}

```