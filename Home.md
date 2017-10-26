Welcome to the training wiki!

Date|Contest|Rank|A| B | C | D | E | F | G | H | I | J | K | L | M
----|-------|----|-|---|---|---|---|---|---|---|---|---|---|---|---
2017-10-15|2017 Fall Waterloo Local||:o:|:o:|:o:|:o2:|:o2:
2017-10-16|NCPC 2017| |:x:|:o:|:x:|:o2:|:o2:|:x:|:o:|:x:|:o:|:o:|:o2:

## 2017 Fall Waterloo ACM Local Contest
- [X] D. Drama
- [X] E. English

### D
trick + 第二类斯特林数
#### 第二类斯特林数
*Stirling number of the second kind*  
number of ways to partition n elements into k nonempty subsets

### E
~~容斥。~~
离散化 + 暴力
## Nordic Collegiate Programming Contest (NCPC 2017)
- [ ] A Airport Coffee
- [ ] C Compass Card Sales
- [x] D Distinctive Character [代码](http://codeforces.com/gym/101572/submission/31435405)
- [ ] F Fractal Tree
- [ ] H Hubtown 
- [x] K Kayaking Trip [代码](http://codeforces.com/gym/101572/submission/31732408)

### D
考虑两个二进制串不同的（对应）位的个数，称为「差异度」。比如，`101` 和 `100` 的差异度为 1。  
建图： 2^k 个点，每个点代表一个数；若两个数（点） a, b 差异度为1，则在两点间连一条无向边。  
这个图满足：a, b 两点的距离 = a, b 的差异度  
数 v 与 输入的 n 个数的相似度的最大值即差异度的最小值。  
相似度的最大值最小即差异度的最小值最大。  
在原图上将这 n 个点缩为 1 个点 s, 以s为源求最短路，取距 s 最远的点即可。

### K
二分 + 贪心
 