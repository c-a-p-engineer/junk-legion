# JUNK LEGION

壊して、奪って、組み上がれ。

A modular robot survivor game. Salvage, attach, fight, dismantle, and rebuild your machine.

## Play

https://c-a-p-engineer.github.io/junk-legion/

## Prototype 0.2

- Canvas 2D / vanilla JavaScript、依存パッケージなし。PC・タッチ操作。
- 自動射撃、部品回収、方向指定で砲台・装甲・推進器を増設。
- 個別HP、接続グラフの切断、緊急パージによる軽量化と範囲攻撃。
- 追跡・回収・射撃型の敵、残骸による敵の成長、4分で大型ボス出現。5分生存またはボス撃破で勝利。

## Smartphone — one-thumb mode

縦画面に収まるHUDと下部操作。画面下側を親指でドラッグして移動し、指を離すと戦闘時間が停止する。停止中に下部ボタンで部品を装着・パージでき、次のドラッグで再開。装着方向は最後の移動方向、パージはその反対方向を優先する。攻撃・残骸回収は自動。独立した停止ボタンも利用可能。

## Controls

- WASD / 矢印 / タッチドラッグ：移動
- 方向ボタン：装着・パージ方向
- 1 / 2 / 3 またはボタン：砲台 / 装甲 / 推進器
- Q / Space：緊急パージ
- P：一時停止

## Local development

`python -m http.server 8000 --directory docs` を実行して http://localhost:8000 を開く。ビルド不要。

GitHub Pages: Settings > Pages > Deploy from a branch > master /docs.

初版はゲーム性の試作。専用物理エンジン、僚機、敵同士の合体、音響、正式アートは未実装。
