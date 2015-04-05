[源代码传送门](https://github.com/arrowrowe/ilex/blob/master/src/lib/Validate.php) (已有[测试样例](https://github.com/arrowrowe/ilex/blob/master/Test/ValidateTest.php).)

- 关于 `Validate::batch($values, $rulePackages)`
    - `$rulePackages` 中, 每个 rule package 对应 `$values` 中的一个元素. 若 `$values = [$key => $value]`, 则 `$rulePackages` 中相应的 rule package 可以是 `$key => [...]` 或 `['name' => $key, ...]`.
    - 每个 rule package 对应任意多个 rule, 每个 rule 是 `$ruleName => [..., 'message' => $ruleMessage]`.
    - 如果所有元素的所有规则均通过, 则返回 `True`, 否则返回一个数组的数组, 其中每个数组对应 `$values` 中的一个有错元素, 是该元素的为通过的 rule 的 message 的集合, 详见测试样例.
    - 特殊规则
        - `require` 和 `default`. 当 `$values` 中没有与当前 rule package 对应的元素时,
            - 若指定 `default` 则置默认.
            - 若未指定 `default` 且指定 `require` 则记错.
            - 若未指定 `default` 且未指定 `require` 则略过.
        - `type`. `int` 与 `float` 会验证**字符串**是否符合, 若符合则转换. 还支持 `array`.
        - `all`. 会遍历 `$value`, 将当前 rule 作为 rule package 来验证数组 `$value` 的每个元素.
    - 普通规则
        - 正则 `re`. 可以指定 `pattern`, 也可指定 `type` 以使用 `Validate::$patterns` 中的常用正则.
        - 是否相等, 包括弱相等 `eq`, 弱不等 `ne`, 强相等 `same`, 强不等 `diff`.
        - 比较, 包括 `gt`, `lt`, `ge`, `le`.
        - 取 `int` 比较, 取 `float` 比较, 取数组元素数量比较, 取字符串长度比较等, 详见源代码.
        

`// Todo: English Version...`