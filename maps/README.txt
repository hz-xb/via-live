ViaPro 共享雷达 地图包
=====================
目录结构（整包放到 /data/GPTml/maps）：
  /data/GPTml/maps/catalog.json            地图清单（页面据此自动识别/手动切换）
  /data/GPTml/maps/previews/*.webp         缩略底图（先铺粗底，瓦片到大图再覆盖）
  /data/GPTml/maps/<地图ID>/tiles/{z}/{x}/{y}.webp   瓦片金字塔

安装：
  1) 用 MT管理器/ES 把本压缩包里的 maps 文件夹整个解到 /data/GPTml/
     （最终路径必须是 /data/GPTml/maps/catalog.json 能直接打开）
  2) 或者电脑上： adb push maps /data/GPTml/
  3) 房主端 ViaPro 设置→网络雷达 打开共享，队友浏览器打开 手机IP:8899
  4) 页面 ⚙ 里可切「当前地图」，也可以留在自动识别

说明：
  · 地图不进安装包，换图/加图只动这个目录，不用重编二进制
  · 瓦片缺失的地图在 catalog 里为 available=false，页面不会选到
  · 本包共 16 张图、11097 张瓦片
