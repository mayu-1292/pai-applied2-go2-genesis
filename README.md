# PAI応用2 最終課題：Genesis × Unitree Go2 障害物回避シミュレーション

Google Colab 上の Genesis 物理エンジンで Unitree Go2 四脚ロボットを制御し、経路上の障害物を右側（-Y方向）へ回避しながらターゲットボックスへ向かうシミュレーションです。

## ファイル構成
- `code.py`: Genesis シーン構築、2段階ステップ歩容制御、障害物回避ロジック、75秒MP4動画出力コード

## 実行環境
- Google Colab（Tesla T4 GPU 推奨 / CPU フォールバック対応）
- Genesis 1.6.0
- Python / PyTorch / NumPy / imageio / ffmpeg

## 実行方法
1. Google Colab で新規ノートブックを開く（ランタイム → ランタイムのタイプを変更 → T4 GPU）。
2. Genesis 等の必要パッケージをインストールする。
3. `code.py` の内容をセルに貼り付けて実行する。
4. 実行完了後、Mac互換の H.264 動画（`genesis_submission_75s.mp4`、約75秒）が自動ダウンロードされる。

## 主な工夫点
- 接地期・遊脚期を分離した2段階ステップ波による前進歩容（`freq=3.8`, `amp=0.16`）
- 遊脚期の `calf` 引き上げ強化および `hip` オフセット制限による右折回避時の引っかかり防止
- クォータニオンを用いた転倒検知（`up_z < 0.78`）と関節可動域クリッピング
- `ffmpeg`（`libx264` / `yuv420p` / `+faststart`）による macOS 互換MP4出力
