# 第 74 课：用另一数量复核同一String Catalog键

- 日期：2026-12-22
- 课程序号：第 74 课
- 知识点：保留 Scheme 的语言地区，只改变数量并记录实参、变体和界面文案

## 用途或适用场景

一个数量的显示已能复查时，用第二个数量观察同一语言目录中的变体选择。

## 核心概念

Swift 本地化数量的类别由目标语言决定。用第73课的三联读数逐个核对输入值、目录证据与界面结果。

## 最小代码或操作示例

```text
LOC-01 / 原键 / 第73课同一 Scheme 和 Language、Region
先复跑输入 1 → 抄原断点实参、实际数量变体和文案
再跑输入 2 → 同一断点与同键 → 依该语言规则核对实际变体和文案
```

沿用原 String(localized:) 调用与 Xcode 中同一 String Catalog。保留练习里的已改英语 One，不修改其他翻译。

## 3～5 分钟练习

假设本轮使用英语，输入 2 与断点实参均为 2，写出接下来要对照的条目。

## 参考答案

查同一键的英语 Other 变体，抄该条目的文本并与实际界面比较。若本轮实际用其他语言，按该语言的规则填写。

## 与上一课的联系

第72课按首个偏差选入口，第73课保存三联证据。本课只为同一键加入第二个数量。下一课可从偏差的一行定位其目录键或调用实参。

## 时效校验

时效校验：2026-12-22（Apple Xcode String Catalog 与本地化测试在线文档，沿用 Xcode 15+ 和原部署目标）

## 官方参考

- [Xcode String Catalog 和复数变体](https://developer.apple.com/documentation/xcode/localizing-and-varying-text-with-a-string-catalog.md)
- [运行应用检查本地化](https://developer.apple.com/documentation/xcode/testing-localizations-when-running-your-app.md)
