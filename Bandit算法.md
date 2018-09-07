bandit主要解决推荐系统中的两个问题：EE问题和冷启动问题。EE问题主要涉及到平衡准确和多样性，冷启动问题涉及到产品运营等一系列东西。

## 一. bandit算法
bandit算法中需要量化的一个核心问题：错误的选择有多大遗憾，使遗憾尽可能少。累计遗憾公式表述为
$$R_T=T\mu^*-\sum_{t=1}^T\mu_j(t)$$
其中$\mu^\*$是选中最佳的臂的期望收益，$\mu_j(t)$是第$t$次试验选中臂$j$的期望收益。

## 二. 汤姆森采样
汤姆森采样过程如下
1. 假设每个臂是否产生收益，其背后有一个概率分布，产生收益的概率为$p$。
2. 我们不断地试验，去估计出一个置信度较高的概率$p$的概率分布就能近似解决这个问题了。
3. 怎么能估计概率$p$的概率分布呢? 答案是假设概率$p$的概率分布符合$beta(wins,lose)$分布。
4. 每个臂都维护一个$beta$分布的参数，每次试验后选中所有臂产生的随机数中最大的那个臂去摇，有收益则该臂的$wins$增加1，否则该臂的$lose$增加1。

## 三. beta采样函数
函数具体实现论文为：[R. C. H. Cheng (1978). Generating beta variates with nonintegral shape parameters. Communications of the ACM, 21, 317–322.](https://zh.scribd.com/document/313383361/Cheng-R-C-H-Generating-Beta-Variates-With-Nonintegral-Shape-Parameters#)

也可以通过gamma函数实现，具体参考：[Sampling from a BetaDistribution is slow](https://issues.apache.org/jira/browse/MATH-1153)

beta采样函数C++实现如下
```c++
#include <iostream>
#include <string.h>
#include <stdio.h>
#include <fstream>
#include <sstream>
#include <math.h>
#include <ctime>

using namespace std;

double BetaDist(double alpha, double beta) {
  double a = alpha + beta;
  double b = sqrt((a - 2) / (2 * alpha * beta - a));
  if (std::min(alpha, beta) <= 1.0) {
    b = std::max(1.0 / alpha, 1.0 / beta);
  }
  double c = alpha + 1.0 / b;
  double w = 0;
  bool reject = true;
  while (reject) {
    double u1 = 1.0 * rand() / RAND_MAX;
    double u2 = 1.0 * rand() / RAND_MAX;
    double v = b * log(u1 / (1 - u1));
    w = alpha * exp(v);
    reject = (a * log(a / (beta + w)) + c * v - log(4.0)) < log(u1 * u1 * u2);
  }
  return (w / (beta + w));
}

int main() {
  double m = 50;
  double n = 50;
  for (int i = 0; i < 100; i++) {
    cout << BetaDist(m, n) << endl;
  }
  return 0;
}
```

