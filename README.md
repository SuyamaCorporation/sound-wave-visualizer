# 音波形 ジェネレーター ビジュアライザー
サイン波・矩形波・三角波・ノコギリ波の合成をCanvas描画し、AudioContextで実音再生。

## 機能
- 4基のオシレーター（サイン波・矩形波・三角波・ノコギリ波）を個別ON/OFF
- 各オシレーターの周波数（1〜8倍音）・振幅・位相をスライダーで調整
- 表示モード3種：合成波のみ / 各成分を帯状分割表示 / 重ね合わせ（上半分:各成分 + 下半分:合成）
- 再生ボタンでAudioContextを使った実音合成再生（Web Audio API）
- アニメーション再生中は波形が時間方向に流れる
- フーリエ級数の視覚的理解ツールとして機能
- キーボードショートカット（スペース:再生停止 / 1-3:表示モード切替）
- リセットボタンでデフォルト状態に戻す

## 技術
- HTML/CSS/JavaScript (Vanilla)
- Tailwind CSS CDN
- Canvas API（波形描画・アニメーション）
- Web Audio API（AudioContext・OscillatorNode・GainNode）
