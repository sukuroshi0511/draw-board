# draw-board

ブラウザだけで一緒に描ける共有お絵描きボード。アカウント不要。

公開ページ: https://sukuroshi0511.github.io/draw-board/

- 名前を入れて「部屋を作る」→ 招待リンクを相手に送る
- 筆圧・手ぶれ補正・間引かれた入力点の取得（getCoalescedEvents）に対応
- 通信は PeerJS（WebRTC）。部屋を作った人が中継役で、その人が閉じると部屋は終了
