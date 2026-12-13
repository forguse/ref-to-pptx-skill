# 字体来源与版本核对

优先从作者或项目发布页获取字体。下面三款暂未确认可直接核验的作者单款下载页，列出其他仓库里与样张文件一致的版本。链接指向固定提交的文件页，方便核对。本站不托管这三款字体，也不会自动下载第三方仓库中的文件。

| 字体 | 授权线索 | GitHub 文件页（非官方） |
| --- | --- | --- |
| 江城尖刃黑 | [字体发布资料](https://www.maoken.com/freefonts/7208.html) | [dengcao/free-fonts](https://github.com/dengcao/free-fonts/blob/8149a36661d12860220d09dd0217cd6f11c2ead6/%E5%85%8D%E8%B4%B9%E5%95%86%E7%94%A8%E5%AD%97%E4%BD%93%EF%BC%88%E5%85%B11328%E6%AC%BE%2C1328%20free%20commercial%20fonts%EF%BC%89/%E4%B8%AD%E6%96%87%E5%AD%97%E4%BD%93%EF%BC%88%E5%85%B1348%E6%AC%BE%EF%BC%8C348%20Chinese%20fonts%EF%BC%89/%E6%B1%9F%E5%9F%8E%E5%B0%96%E5%88%83%E9%BB%91%E5%AD%97%E4%BD%93.ttf) |
| 江城律动宋 | [字体发布资料](https://www.maoken.com/freefonts/7041.html) | [dengcao/free-fonts](https://github.com/dengcao/free-fonts/blob/8149a36661d12860220d09dd0217cd6f11c2ead6/%E5%85%8D%E8%B4%B9%E5%95%86%E7%94%A8%E5%AD%97%E4%BD%93%EF%BC%88%E5%85%B11328%E6%AC%BE%2C1328%20free%20commercial%20fonts%EF%BC%89/%E4%B8%AD%E6%96%87%E5%AD%97%E4%BD%93%EF%BC%88%E5%85%B1348%E6%AC%BE%EF%BC%8C348%20Chinese%20fonts%EF%BC%89/%E6%B1%9F%E5%9F%8E%E5%BE%8B%E5%8A%A8%E5%AE%8B.ttf) |
| 素材集市社会体 | [100font 单款页](https://www.100font.com/thread-234.htm) | [KonghaYao/chinese-free-web-font-storage](https://github.com/KonghaYao/chinese-free-web-font-storage/blob/6ba8b01e2415e6dd7cd6f67890806ed23175a31b/packages/scjssh/fonts/%E7%B4%A0%E6%9D%90%E9%9B%86%E5%B8%82%E7%A4%BE%E4%BC%9A%E4%BD%93.otf) |

这三个文件的内嵌许可均标为 [SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/)。使用前请复核原文件所附的版权和许可声明。按该许可转发字体文件时须保留版权声明、附上许可全文，不能单卖字体。修改时还要核对保留名称等条款。

## 如何核对版本

在 Windows PowerShell 中将路径换成实际文件，运行 `Get-FileHash -Algorithm SHA256 -LiteralPath '字体文件路径'`。macOS 可用 `shasum -a 256 '字体文件路径'`，Linux 可用 `sha256sum '字体文件路径'`。

下列 SHA-256 只用于核对文件是否相同。若指纹不同，或下载页、文件和作者声明相互矛盾，请先核实具体版本的授权。

**江城尖刃黑**

`c53d09095f11822adf4483007bb9ea59a157a2d3023f3674403c42c1a0180c67`

**江城律动宋**

`1a5ebfbd5908b94558c1067e1656b6509f4c04c06bf4a4615d3ad3b5c68eadcb`

**素材集市社会体**

`ffbe577d225fbc7ebaa3e55d1af24a91f866c857b0dd58e76a861f270aa5d06b`
