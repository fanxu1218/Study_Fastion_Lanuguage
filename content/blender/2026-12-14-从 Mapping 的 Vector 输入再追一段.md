# 第 68 课：从 Mapping 的 Vector 输入再追一段

- 日期：2026-12-14
- 课程序号：第 68 课
- 知识点：区分直接 Mapping 输出与输入坐标来源

## 用途或适用场景

第67课在原对象的 Image Texture 记录了 Mapping 输出。接手者还需要知道这条节点链使用哪组输入坐标。

## 核心概念

Mapping 处理 Vector 输入并输出经过变换的坐标。记录一条连线的两个插口，能保留来源和直接接到 Image Texture 的位置。

## 最小代码或操作示例

```text
在第65课副本选择原对象和材质槽，打开 Shader Editor。
沿第67课的 Image Texture Vector 线找到原 Mapping。
从 Mapping 的 Vector 输入沿已有连线左移一段，抄上游节点和输出插口。
```

沿原视角查看，不改连线。输入未连接时标记未连接，并记录 UI 显示的输入值。已有读数继续保留 Mapping 的输出路径。

## 3～5 分钟练习

若连线为 Texture Coordinate 的 UV → Mapping 的 Vector → Image Texture 的 Vector，填写两个来源字段。

## 参考答案

Image Texture 的直接来源是 Mapping 的 Vector 输出。Mapping 的输入来源是 Texture Coordinate 的 UV 输出。两列分别写，不把上游端误作直接端。

## 与上一课的联系

第66课归并对象记录，第67课标记直接来源。本课只沿 Mapping 输入追一段。下一课可核对这个 UV 输出所在对象的活动渲染 UV 图。

## 时效校验

时效校验：2026-12-14（Blender 5.3 当前与 5.2 LTS Mapping、Texture Coordinate、Image Texture 手册，使用原项目副本）

## 官方参考

- [当前 Image Texture](https://docs.blender.org/manual/en/latest/render/shader_nodes/textures/image.html)
- [渲染 UV 的选择](https://docs.blender.org/manual/en/5.3/modeling/meshes/uv/uv_texture_spaces.html)
- [Blender 5.2 LTS 节点](https://docs.blender.org/manual/en/5.2/render/shader_nodes/textures/image.html)
- [纹理坐标输出](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html)
- [5.2 LTS 纹理坐标](https://docs.blender.org/manual/en/5.2/render/shader_nodes/input/texture_coordinate.html)
- [Mapping 当前手册](https://docs.blender.org/manual/en/latest/render/shader_nodes/utilities/vector/mapping.html)
- [Mapping 5.2 LTS](https://docs.blender.org/manual/en/5.2/render/shader_nodes/utilities/vector/mapping.html)
