# zmk-naginata 記号出力の JIS/IME 対応化

## 目的

`eswai/zmk-naginata` の記号出力を、**共用PC（他人のマシン）で追加インストールなしに使える**形へ改修する。

現状、編集モードの記号入力は Unicode 直接入力に依存しており、Windows では WinCompose、macOS では「Unicode 16進数入力」+ Karabiner-Elements のインストールが必要（README「編集モードへの対応」節）。共用PCではこれらを導入できない。

## ゴール

記号を 3 層に分類し、環境依存度の低い順に出力手段を切り替える。

- **Tier 1** — JIS配列に物理的に存在する記号。素のキーコードを送る。MS-IME / mozc / ことえり すべてで動作。
- **Tier 2** — mozc（Google日本語入力）既定のローマ字テーブルにある `z` 始まりシーケンス。mozc 系のみ。Kconfig で切替。
- **Tier 3** — 上記いずれでも到達できない記号。**現行の Unicode 送出をそのまま維持する。**

## 非ゴール

- ユーザー辞書・ローマ字テーブルのカスタマイズを前提とした実装（共用PCで設定できないため）
- 編集モード（カーソル移動・選択・コピペ）のロジック変更。ここは元々実キーコードなので触らない。
- 薙刀式の記号面のキー配置変更。配置は upstream のまま、**出力手段だけ**を差し替える。

---

## 前提知識（実装前に把握すること）

### 薙刀式は IME にローマ字を送る

Tier 1 / Tier 2 の出力は IME が受け取って変換する。したがって:

- IME が**ローマ字入力モード**でないと成立しない（かな入力モードでは崩れる）。これは仕様として許容する。
- 出力は**未確定バッファ**に入る。確定操作が別途必要。

### Tier 2 は編集モードで使えない

Tier 2 は未確定文字列を経由するため、カーソル操作と併用すると壊れる。**Tier 2 の記号は、かなモードの記号面にのみ配置し、編集モード中は Tier 3（Unicode）へフォールバックさせること。**

Tier 1 も未確定バッファ経由だが、1打鍵で確定可能な文字（`、` `。` `ー` 等）は IME が即座に確定するため実害が小さい。

### MS-IME は `z` 系を解釈しない

`zh` `zl` などのシーケンスは Google日本語入力 / ATOK 系の慣習で、MS-IME には存在しない。Tier 2 を既定で有効にしてはならない。

### ZMK は US キーコードしか送れない

JIS 配列のドライバ下では、物理キーの HID usage と刻印の対応が US と異なる。下表の対応を必ず使うこと。**特に `）` は US の `LS(N0)` ではなく `LS(N9)`。**

---

## Tier 1 対応表（必須実装）

| 出力 | JIS刻印 | ZMK バインディング |
|---|---|---|
| 、 | `,` | `&kp COMMA` |
| 。 | `.` | `&kp DOT` |
| ・ | `/` | `&kp SLASH` |
| ー | `-` | `&kp MINUS` |
| 「 | `[` | `&kp RBKT` |
| 」 | `]` | `&kp NUHS` |
| ＜ | Shift+`,` | `&kp LS(COMMA)` |
| ＞ | Shift+`.` | `&kp LS(DOT)` |
| （ | Shift+`8` | `&kp LS(N8)` |
| ） | Shift+`9` | `&kp LS(N9)` |
| ！ | Shift+`1` | `&kp LS(N1)` |
| ？ | Shift+`/` | `&kp LS(SLASH)` |
| ＊ | Shift+`:` | `&kp LS(SQT)` |
| ＋ | Shift+`;` | `&kp LS(SEMI)` |
| ＝ | Shift+`-` | `&kp LS(MINUS)` |
| ～ | Shift+`^` | `&kp LS(EQUAL)` |
| ＃ | Shift+`3` | `&kp LS(N3)` |
| ％ | Shift+`5` | `&kp LS(N5)` |
| ＆ | Shift+`6` | `&kp LS(N6)` |
| ＠ | `@` | `&kp LBKT` |
| ：| `:` | `&kp SQT` |
| ；| `;` | `&kp SEMI` |
| ＾ | `^` | `&kp EQUAL` |
| ￥ | `¥` | `&kp INT3` |
| ｜ | Shift+`¥` | `&kp LS(INT3)` |
| ＿ | Shift+`_` | `&kp LS(INT1)` |
| ｛ | Shift+`[` | `&kp LS(RBKT)` |
| ｝ | Shift+`]` | `&kp LS(NUHS)` |
| 全角空白 | Shift+Space | `&kp LS(SPACE)` |

**既知のブレ**: JIS の `]` は HID 0x32（`NUHS`）を送るのが標準だが、キーボード・OS の組み合わせによっては 0x31（`BSLH`）が期待される場合がある。`CONFIG_NAGINATA_JIS_BRACKET_ALT` のようなビルドオプションで `NUHS` / `BSLH` を切り替えられるようにすること。

---

## Tier 2 対応表（Kconfig で任意有効化）

| 出力 | シーケンス | ZMK バインディング |
|---|---|---|
| ← | `zh` | `&kp Z &kp H` |
| ↓ | `zj` | `&kp Z &kp J` |
| ↑ | `zk` | `&kp Z &kp K` |
| → | `zl` | `&kp Z &kp L` |
| 〜 | `z-` | `&kp Z &kp MINUS` |
| 『 | `z[` | `&kp Z &kp RBKT` |
| 』 | `z]` | `&kp Z &kp NUHS` |
| ‥ | `z,` | `&kp Z &kp COMMA` |
| … | `z.` | `&kp Z &kp DOT` |
| ・ | `z/` | `&kp Z &kp SLASH` |

`・` は Tier 1 に同じ出力があるため、Tier 2 版は実装しなくてよい。

---

## Tier 3（Unicode 維持）

Tier 1 / Tier 2 のいずれにも該当しない記号は、**現行の Unicode 送出コードパスをそのまま使う**。

該当が想定される記号（実際の集合は既存の記号テーブルから確定させること）:

```
【 】 《 》 〔 〕 ※ ―（ダッシュ） ‥ …（Tier 2 無効時） ←↓↑→（Tier 2 無効時）
```

Unicode 送出に必要なホスト側設定（WinCompose / Karabiner）が無い環境では、これらは何も出力されないか化ける。**それは許容する。** README にその旨を明記すること。

---

## 実装方針

### 1. 記号の出力手段を抽象化する

現在は記号 → Unicode コードポイントの単一パスになっているはず。これを次の構造に置き換える。

```c
typedef enum {
    NG_SYM_KEYCODE,   // Tier 1: 単一キーコード（修飾込み）
    NG_SYM_SEQUENCE,  // Tier 2: 複数キーコードの連続送出
    NG_SYM_UNICODE,   // Tier 3: 既存の Unicode 送出
} ng_symbol_kind_t;

typedef struct {
    ng_symbol_kind_t kind;
    union {
        struct { uint16_t keycode; } kc;        // 例: LS(N9)
        struct { const uint16_t *keys; uint8_t len; } seq;
        struct { uint32_t codepoint; } uc;
    };
} ng_symbol_t;
```

記号テーブルを `ng_symbol_t` の配列に置き換え、送出関数はディスパッチのみを行う。

### 2. ビルド時にフォールバックを解決する

`CONFIG_NAGINATA_MOZC_SYMBOLS` が無効なとき、Tier 2 のエントリは Tier 3（Unicode）にフォールバックする。実行時分岐ではなくビルド時にテーブルを確定させ、フラッシュ容量を無駄にしないこと。

### 3. 編集モード中の Tier 2 抑止

編集モードのコンテキストでは、Tier 2 のエントリを Tier 3 として扱う。モジュールが編集モードの状態を保持しているはずなので、その状態を送出関数に渡す。

### 4. Kconfig

```
config NAGINATA_JIS_SYMBOLS
	bool "JISキーコードによる記号出力を有効にする"
	default y

config NAGINATA_MOZC_SYMBOLS
	bool "mozc既定のz系シーケンスによる記号出力を有効にする"
	default n
	help
	  MS-IME はこのシーケンスを解釈しません。
	  共用PCで使う場合は無効のままにしてください。

config NAGINATA_JIS_BRACKET_ALT
	bool "JISの ] に NUHS ではなく BSLH を使う"
	default n
```

---

## 受け入れ条件

1. `CONFIG_NAGINATA_JIS_SYMBOLS=y` / `CONFIG_NAGINATA_MOZC_SYMBOLS=n` のビルドで、Tier 1 の全記号が MS-IME（JIS配列・ローマ字入力モード）で正しく出力される。
2. 同ビルドで、Tier 2 相当の記号（矢印・『』・…）が Unicode 経路で送出される。
3. `CONFIG_NAGINATA_MOZC_SYMBOLS=y` のビルドで、Tier 2 の記号が mozc 上で `z` シーケンス経由で出力される。
4. 編集モード中は、Kconfig の設定にかかわらず Tier 2 のシーケンスが送出されない。
5. Tier 1 / Tier 2 のいずれも、Unicode 用のホスト側設定なしで動作する。
6. 既存のかな入力（濁音・半濁音・同時押し・拗音）の挙動に一切の回帰がない。
7. `west build` が既存の設定でエラーなく通る。

## 実装前に確認すべきこと

- `src/` および `include/zmk_naginata/` 内で、記号テーブルと Unicode 送出関数が実際にどのファイル・どの関数にあるか特定する。
- 編集モードの状態がどこで保持されているか特定する。
- 上記 Tier 3 の記号一覧は推定。既存テーブルを読み、Tier 1 / Tier 2 に振り分けられない記号を実際に列挙して確定させる。
- upstream への追従を考え、差分は記号テーブルと送出関数に局所化すること。かな変換ロジックには触れない。

## ドキュメント更新

README に次を追記する。

- 3 層構成の説明と、どの Tier がどの IME で動くか
- Kconfig オプションの一覧と、共用PC で使う場合の推奨設定
- 「IME をローマ字入力モードにしておく必要がある」旨
- Tier 3 の記号は従来どおり WinCompose / Karabiner が必要である旨
