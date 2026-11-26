# Compact issue template

Default to a brief problem statement followed by observable expected results. Omit headings when they add no clarity. The title is a separate Linear field; do not repeat it inside the body.

## Feature example

Title: 支持将收藏地点移动到其他列表

```markdown
目前收藏地点无法调整所属列表。

- [ ] 用户可以选择另一个列表并移动地点。
- [ ] 移动后，地点从原列表移除并出现在目标列表。
```

## Small fix example

Title: 修复返回列表后滚动位置重置

```markdown
从地点详情返回列表后，列表会回到顶部。返回时应保留进入详情前的滚动位置。
```

A small fix can be one paragraph. Use checkboxes when separate outcomes help acceptance; leave them unchecked. There is no required number of criteria and no mandatory Given/When/Then format.

Add scope limits, dependencies, references, or a short manual verification step only when needed to understand or accept the work. Do not fill empty sections or repeat the same requirement under multiple headings.
