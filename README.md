# Kris Collage

相片拼貼工具 — 仿底片感 IG 版型（背景 + 置中小圖 + 標題文字），純前端 Canvas 製作，輸出時以背景原圖解析度 1:1 繪製，不犧牲畫質。

Live: https://jellyfish1456.github.io/kris_collage/

「Fast Cut 影片」模式會把多張照片（建議 30 張）自動剪成 8 秒的 9:16 快剪 MP4，全程在瀏覽器內編碼（WebCodecs），照片不會上傳。MP4 封裝使用 [mp4-muxer](https://github.com/Vanilagy/mp4-muxer)（MIT，見 `vendor/`）。
