# Enigma_01 ファームウェア（キーマップ）

Enigma_01 のファームウェアとキーマップです。総合案内とビルドガイドは[こちら](https://github.com/nazuna293/Enigma_01)です。

## 2つの版

| 版 | ブランチ | キーマップを画面で変える | 中身 |
|:-|:-|:-|:-|
| **DYA 版**（おすすめ） | `dya` | [DYA Studio](docs/DYA_Studio.md) でキーの割り当て・レイヤー・**同時押し・マクロ**まで。[ZMK Studio](docs/ZMK_Studio.md) も使える | cormoran さんの ZMK と、同時押し・マクロを画面で編集するモジュール |
| **公式版** | `zmk-main` | [ZMK Studio](docs/ZMK_Studio.md)・[DYA Studio](docs/DYA_Studio.md) でキーの割り当てとレイヤー | 公式の ZMK |

キーの並び（初期キーマップ）は、2つの版で同じです。ファームは [Releases](https://github.com/nazuna293/zmk-Enigma_01-user-config/releases) からダウンロードできます（1.0u 配列のもの。1.5u・2.0u 配列は、書き込んだあと Studio で物理配置を切り替えます）。

## 完成品をお持ちの方へ

組み立て済みでお届けした完成品にも、Releases の新しいファーム（DYA 版をおすすめします）を書き込めます。キーボードの定義は、完成品のときと同じです。

- 書き込み方は、ビルドガイドの[ファームウェアの書き込み](https://github.com/nazuna293/Enigma_01/blob/main/docs/firmware.md#書き込む)と同じです（アッパーケースのリセットボタンをすばやく2回押す）
- 以前に Studio で変えたキーマップは、新しいファームを書き込んでも本体に残ることがあります（崩れて残ることもあります）。書き込んだあとキーの割り当てを確かめ、このページの[初期キーマップ](#初期キーマップ)に戻したいときは、Studio の設定の初期化（ZMK Studio の「Restore Stock Settings」）を使ってください（実機で確認中）
- 1.5u・2.0u 配列の方は、書き込んだあと Studio で物理配置を切り替えます（[配列を切り替える](https://github.com/nazuna293/Enigma_01/blob/main/docs/firmware.md#配列を切り替える)）
- Studio で「ロックされている」と出たら、B を押したまま D の位置を押して解除します
- 完成品の使い方は、[完成品の版のページ](https://github.com/nazuna293/Enigma_01/tree/be4fd81a1f595209a301dc2f24acc37bad779dec)にあります。以前のファームのままでよい方は、`v1.0` ブランチをお使いください

## 初期キーマップ

![初期キーマップ（1.0u 配列）](https://raw.githubusercontent.com/nazuna293/zmk-Enigma_01-user-config/zmk-main/keymap-drawer/Enigma_01_a.svg)

ほかの配列の図は[こちら](docs/keymap.md)です。

### レイヤー
| 番号 | 名前 | 入り方 | 中身 |
|:-:|:-|:-|:-|
| 0 | Base | ― | 文字 |
| 1 | Num | Space を押している間 | 数字・Ctrl の近道（コピー・貼り付けなど）・PageUp/Down |
| 2 | Sym | Enter を押している間 | 記号・F1〜F12 |
| 3 | Macro | BS＋Enter の同時押し | 空き。Studio で自由に割り当てる |
| 4 | Set | B を押している間 | Bluetooth・US/JIS の切り替え・Studio のロック解除・書き込みモード・再起動・PrintScreen／Insert／Home／End／PageUp／PageDown など |
| 5 | Alt | 左上のキーを押している間 | 右上で Alt+Tab |
| 6 | Win | 右上のキーを押している間 | 左上で Win+Tab |

### 1つのキーに2つの役割があるもの
| キー | タップ | 2回タップ | 押している間 |
|:-|:-|:-|:-|
| 左上 | F2 | F4 | Alt のレイヤー（右上で Alt+Tab） |
| 右上 | F7 | F8 | Win のレイヤー（左上で Win+Tab） |
| Q の位置 | Tab | ― | Ctrl |
| L の右 | `:` | `;` | ― |
| M の右 | `,` | `.` | ― |
| ↑ の右 | `/` | ― | 右 Shift |
| 左下 | Caps Word | ― | Shift |
| B | B | ― | Set のレイヤー |

### 同時押し（Base）
| 押すキー | 出る文字 |
|:-|:-|
| Tab＋W | Q |
| 左上＋Tab | Esc |
| I＋O | `-` |
| O＋P | `^` |
| L＋`:` | `@` |
| ↑＋`/` | `_` |
| K＋L | Delete |
| A＋Space | 無変換（IME オフ） |
| `:`＋Enter | 変換（IME オン） |
| BS＋Enter | Macro のレイヤー |

Num のレイヤーでは、さらに `/` `*` `=` Enter の同時押しがあります。

> [!WARNING]
> 1.0u のファームを 1.5u・2.0u に切り替えて使うと、Enter を使う同時押し（`:`＋Enter、BS＋Enter、Num の Enter＋`/`）が、Enter ではなく ← の位置で働くおそれがあります（同時押しは、切り替えた後の配列のキーの番号で決まるため。実機で確認中）。DYA 版なら、DYA Studio で同時押しのキーを選び直せます。

## US 配列と JIS 配列
キーマップは US 配列のキーで書いてあり、JIS 配列のパソコンでは記号の位置を合わせて送ります（[layout-shift](https://github.com/kot149/zmk-layout-shift)）。切り替えは、B を押したまま **A の位置で JIS**、**S の位置で US** です。JIS 配列のパソコンでは、最初に一度 JIS に切り替えてください。切り替えた状態は、電源を切っても残ります。

## キーマップを変える
| 方法 | 向いている人 | 変えられるもの | 必要なもの |
|:-|:-|:-|:-|
| [DYA Studio](docs/DYA_Studio.md) | はじめての人（おすすめ） | DYA 版: キーの割り当て・レイヤー名・同時押し・マクロ／公式版: キーの割り当て・レイヤー名 | Chrome か Edge |
| [ZMK Studio](docs/ZMK_Studio.md) | はじめての人 | キーの割り当て・レイヤー名 | ブラウザかアプリ |
| [キーマップのファイルを直接直す](docs/Edit_keymap.md) | 慣れた人 | すべて（ビヘイビアの細かい設定・タイミングなど） | GitHub のアカウント |

Studio で変えた内容は、キーボード本体に保存されます。
