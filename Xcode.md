## info.plist のキャッシュを無効にする
xcconfig で定義している値を変更しても反映されないので、ビルド時に事前処理を加えて変更日時を更新してキャッシュが参照されないようにする。

1. Build Settings で、`INFOPLIST_PREPROCESS`を有効にする
2. Build Phases にスクリプトを追加する
```bash
touch ${TEMP_DIR}/Preprocessed-Info.plist
```