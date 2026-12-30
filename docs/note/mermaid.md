# Mermaid

[官网](mermaid.js.org)

## config

```mermaid
config:
  layout: grid
  flowchart:
    nodeSpacing: 10
    rankSpacing: 20
```

- theme:
    - default、neutral、dark、forest、base
- look:
    - classic、handDrawn
- layout:
    - layered: 默认.
    - elk: 更紧凑.
    - grid: 显式行列摆放, 可控性较强.

- flowchart:
    - nodeSpacing: 同一层节点间距.
    - rankSpacing: 不同层间距.
    - diagramPadding: 外围边距.
    - curve: 连线曲线类型.
        - basis、linear、step、stepBefore、stepAfter、cardinal.
    - wrappingWidth: 节点文本换行宽度.
    - minNodeWidth: 节点最小宽度.

