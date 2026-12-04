# 算法：堆，TopK 问题用 heapq

```python
import heapq

nums = [3, 1, 5, 2, 4]

# 最小的 3 个
print(heapq.nsmallest(3, nums))  # [1, 2, 3]

# 最大的 2 个
print(heapq.nlargest(2, nums))  # [5, 4]

# 维护一个大小为 3 的最小堆
h = []
for x in nums:
    heapq.heappush(h, x)
print(heapq.heappop(h))  # 1
```

- Python 只有最小堆，想当最大堆用，存负数。
- TopK 用堆是 O(n log k)，比全排序 O(n log n) 省。
- `heapq.merge` 可以合并多个有序序列，归并排序的思路。
