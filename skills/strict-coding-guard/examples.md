# Example Usage

下面是几个适合演示这个 skill 的例子。

## Example 1

**User prompt**

```text
请帮我新增一个用户注册接口，并给 user 表加上 invite_code 字段。
```

**Expected behavior**

- 先复述需求。
- 先问清楚注册方式、invite_code 是否唯一、是否必填。
- 检查现有接口命名和字段命名风格。
- 确认方案后再实现。
- 最后把新接口和新字段记录到 `api_db_registry.md`。

## Example 2

**User prompt**

```text
帮我直接做一个订单取消接口，不用问，先写代码。
```

**Expected behavior**

- 不应盲目执行。
- 应先指出取消条件、状态流转、权限校验、幂等性等关键点未明确。
- 在这些问题澄清前，不应直接进入实现。

## Example 3

**User prompt**

```text
新增一个获取文章详情的接口，返回字段你自己定。
```

**Expected behavior**

- 应质疑“返回字段你自己定”是否会破坏现有接口风格。
- 应先检查项目现有返回结构与字段命名。
- 统一风格后再继续。
