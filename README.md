# VRT Sample

reg-cli を使った Visual Regression Testing のサンプル

## セットアップ

```bash
npm install
```

## 使い方

1. 画像を配置

   - `images/expected/` にベースライン画像
   - `images/actual/` に比較対象画像
   - **ファイル名を同じにする**（例: 両方とも `screenshot.png`）

2. VRT 実行

   ```bash
   npm run vrt
   ```

3. `report/index.html` をブラウザで開いて差分を確認
