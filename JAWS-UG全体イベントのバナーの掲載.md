# 手順
JAWS DAYSなどのバナーを掲載したい場合は `/_includes/banner.html` を編集してください。

* 通常のHTMLで記述してください
* 画像を公式サイト内に設置する場合は `/assets/images/` 以下にわかりやすいファイル名で設置してください

# 掲載場所

* HOME 開催予定のイベント部分
* 開催予定のイベントページのカレンダー前

# 掲載例

``` html
<!-- イベントバナー掲載エリア -->
<div><a href="https://jawsdays2022.jaws-ug.jp/" target="_blank"><img src="{{ site.baseurl }}/assets/images/jawsdays2022_header.png" alt="JAWS DAYS 2022" width="950" height="320" /><br>
JAWS DAYS 2022 : 2022年10月08日(土) </a></div>
```