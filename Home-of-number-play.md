Welcome to the number-play wiki!

# 開発メモ
## 2021/8/8
all_rows_permutations2( h=80, base )<p>
深さをRowではなく、数独の左上を０、右下を9x9−1=80としたものに変更しようとしている。今考えると、Rowで回す方が直感的に感じる。

もし3x3の判定が気に食わないなら、Rowのindexが3の倍数−1ずつ検査すれば良いように思う。


