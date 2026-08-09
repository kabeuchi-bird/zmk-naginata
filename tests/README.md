# ビルド検証用の設定

このリポジトリは zmk-config ではなく **ZMK モジュール**なので、単体では
`west build` の対象になりません。そこでモジュールを読み込ませるためだけの
最小限のキーマップとシールドをここに置いています。

`.github/workflows/build.yml` はこの設定を使って、Kconfig の組み合わせごとに
ビルドが通ることを CI で確認します。

## 中身

| パス | 内容 |
|---|---|
| `config/naginata_test.keymap` | `&ng` を全31キー分参照するキーマップ。`naginata.dtsi` の `&ng` は `/omit-if-no-ref/` なので、参照しないと振る舞いが実体化しない。OS切り替え用の `&ng F15`〜`&ng F19` も第2レイヤーで参照している。 |
| `config/boards/shields/naginata_test/` | 4x8 = 32キーのダミーシールド。実在するキーボードではなく、ビルドを通すためだけのもの。 |
| `config/tier/*.conf` | 検証するKconfigの組み合わせ。CIのマトリクスがこのファイル名に対応する。 |

## ローカルで実行する

```sh
# ZMK のワークスペースを用意する (初回のみ)
git clone https://github.com/zmkfirmware/zmk.git
cd zmk
west init -l app
west update
west zephyr-export

# ビルドする
cd app
west build -p -b nice_nano/nrf52840/zmk -- \
  -DSHIELD=naginata_test \
  -DZMK_CONFIG="/path/to/zmk-naginata/tests/config" \
  -DZMK_EXTRA_MODULES="/path/to/zmk-naginata" \
  -DEXTRA_CONF_FILE="/path/to/zmk-naginata/tests/config/tier/default.conf"
```

`tier/default.conf` を `unicode` / `mozc` / `bracket_alt` / `no_persist` に
差し替えると、それぞれの組み合わせを確認できます。

ビルドが通っただけではモジュールが組み込まれたか分からない（モジュールが
読み込まれなくても ZMK 単体のビルドは成功する）ため、CI では
`naginata_func.c.obj` が生成されているか、`naginata_press` が最終ELFに
含まれているかまで確認しています。
