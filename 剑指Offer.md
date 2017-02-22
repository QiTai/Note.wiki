#### 面试题32：[从1到n整数中1出现的次数](https://www.nowcoder.com/practice/bd7f978302044eee894445e244c7eee6?tpId=13&tqId=11184&tPage=1&rp=1&ru=/ta/coding-interviews&qru=/ta/coding-interviews/question-ranking)

```cpp
// WayI : from编程之美
class Solution {
public:
    int NumberOf1Between1AndN_Solution(int n)
    {
        if (n <= 0)
            return 0;
        int highNum = 0;
        int lowNum = 0;
        int curNum = 0;
        int index = 0;
        int count = 0;
        int powNum = 1;
        while (n / powNum) {
            lowNum = n - (n / powNum) * powNum;
            curNum = n / powNum % 10;
            highNum = n / (powNum * 10);
            if (curNum > 1)
                count += (highNum + 1) * powNum;
            else if (curNum == 1)
                count += highNum * powNum + lowNum + 1;
            else
                count += highNum * powNum;
            powNum *= 10;
        }
        return count;
    }
};

```

#### 面试题34:[丑数](https://www.nowcoder.com/practice/6aa9e04fc3794f68acf8778237ba065b?tpId=13&tqId=11186&tPage=2&rp=1&ru=%2Fta%2Fcoding-interviews&qru=%2Fta%2Fcoding-interviews%2Fquestion-ranking)

```cpp
class Solution {
public:
    int GetUglyNumber_Solution(int index) {
        if (index <= 0)
            return 0;

        vector<int> uglyNums;
        uglyNums.push_back(1);

        int min2Indx = 0;
        int min3Indx = 0;
        int min5Indx = 0;
        for (int i = 1; i < index; i++) {
            int minUgly = min(min(2 * uglyNums[min2Indx], 3 * uglyNums[min3Indx]), 5 * uglyNums[min5Indx]);
            uglyNums.push_back(minUgly);
            while (2 * uglyNums[min2Indx] <= minUgly)
                min2Indx++;
            while (3 * uglyNums[min3Indx] <= minUgly)
                min3Indx++;
            while (5 * uglyNums[min5Indx] <= minUgly)
                min5Indx++;
        }
        return uglyNums.back();
    }
};

```