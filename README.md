

# Liquid (Gl)ass
This tweak is incomplete, issues WILL happen.

Nightly builds that contains the bleeding edge changes are available [here](https://github.com/winaviation-tweaks/liquidass/releases/tag/nightly)

And I'm still working on the tweak locally, just be patient :)

## 本 fork 构建改动
- 设置页不再自动弹出「需要注销 / 应用更改」横幅（手动注销入口保留）。
- 返回键点击不再触发振动；开关、滑条、菜单触感不变。
- 性能优化：移除每次触摸的视图层级遍历与写盘调试残留；模糊层几何未变时跳过重设；玻璃材质宿主路由加缓存。
- 玻璃描边改为完整闭合的一圈（even-odd 遮罩挖内缘，外缘复用连续圆角）。

## Localization

Usage: tools/localizations.rb COMMAND [PATH]

  validate                 see if stuff are correct
  clean                    remove unused english keys and translated keys
  sync                     add missing locale keys using english values
  export-template [PATH]   export active english strings to PATH, or stdout

## donation
i only accept crypto for now, wallet addreses:
```
BTC: bc1qlv830emqsffqslns2e3kglkgcdnlag0nfnyj4k
ETH: 0x6245EF47c749D1b5c2830b145cB943a8aD826bea 
LTC: ltc1q7j6vlgvymxdtwm46u0n22h7m4890cexfp22vfm 
DOGE: D76nuR1HWSymSLhFYYhkfpc4JHg1HjvgWD 
SOL: F1rH3PSMHFHXbGLGQiWXGLRaahfYoVULUwhsvrewM37W
TRX: TVuW2KcYBMcr2VAMhYVqYmoT15N3MbZ8eX 
USDC (Polygon): 0x6245EF47c749D1b5c2830b145cB943a8aD826bea 
USDT (Tron/trc-20): TVuW2KcYBMcr2VAMhYVqYmoT15N3MbZ8eX 
```
contact me if you dont see your desired cryptocurrency

### contributions to this tweak are welcomed
