# CLAUDE.md

## キーボード構成

- キーボード: LiNEA40（40% 分割キーボード）
- コントローラー: XIAO nRF52840（`xiao_ble//zmk`）を左右に 1 つずつ
- 左手: ロータリーエンコーダー（`left_encoder` / EC11）
- 右手: トラックボール（PMW3610）。ZMK Studio は右側で有効（`build.yaml` 参照）
- ZMK 本体と各モジュールは cormoran の DYA 版（`config/west.yml`）

## DYA Studio 対応

このファームウェアは DYA Studio に対応している。次の項目は DYA Studio から実機に直接設定でき、**ビルドも書き込みも不要**:

- キーマップ（レイヤー・キー割り当て）
- コンボ
- マクロ
- トラックボール設定（速度・スクロールなど）
- エンコーダーの割り当て

これらの変更依頼には、まず DYA Studio での操作を案内し、`config/LiNEA40.keymap` などのファイル編集は必要なときだけ行う。

## Physical layout（`config/boards/shields/LiNEA40/LiNEA40.dtsi`）

- 座標は 1 キー = 100、左上が原点（x は右、y は下に増える）
- `physical_layout0` のキー配列のほか、DYA Studio 表示用に `trackball0` と `encoder0` の位置（`x` / `y` / `size`）を持つ

## ビルドと書き込み

- ビルドは GitHub Actions（`.github/workflows/build.yml`、マトリクスは `build.yaml`）。push すると自動で走る
- push 後は `gh run watch` で結果を確認する
- dtsi（physical layout など）を変えたときは、ビルドしてできた左右両方のファームウェア（`LiNEA40-left-xiao_ble` と `LiNEA40-right-xiao_ble`）を書き込む
