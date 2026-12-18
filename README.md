<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-graphs">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# python-graphs

[![CI](https://github.com/hexlet-components/python-graphs/actions/workflows/pyci.yml/badge.svg)](https://github.com/hexlet-components/python-graphs/actions/workflows/pyci.yml)
[![Check](https://github.com/hexlet-components/python-graphs/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/python-graphs/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-graphs), образовательного проекта.

## Install

```bash
pip install hexlet-graphs
```

## Usage example

```python
from hexlet.graphs import build_tree_from_leaf, make_joints, sort_tree

tree = [
    "B",
    [
        ["D"],
        [
            "A",
            [
                [
                    "C",
                    [
                        ["F"],
                        ["E"],
                    ],
                ],
            ],
        ],
    ],
]

joints = make_joints(tree)
transformed = build_tree_from_leaf(joints, "C")
# ['C', [
#     ['F'],
#     ['E'],
#     ['A', [
#         ['B', [
#             ['D'],
#         ]],
#     ]],
# ]]

sort_tree(transformed)
# ['C', [
#     ['A', [
#         ['B', [
#             ['D'],
#         ]],
#     ]],
#     ['E'],
#     ['F'],
# ]]
```
