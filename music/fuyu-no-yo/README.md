# 「冬の夜」カフェBGM 制作記録

観音台カフェ向けの、歌詞のないピアノ演奏を制作する作業記録。`docs/` の外に置いた作業用資料であり、ウェブページとしては公開していない。ただし、このリポジトリは公開されるため、push したファイルは誰でも取得できる。

## 再開するとき

最新版は **[fuyu-no-yo-cafe-richer.mscz](fuyu-no-yo-cafe-richer.mscz)**。対応する試聴音源は [fuyu-no-yo-cafe-richer.wav](fuyu-no-yo-cafe-richer.wav)（約2分22秒）。比較用の前段階は [fuyu-no-yo-cafe-smooth.mscz](fuyu-no-yo-cafe-smooth.mscz) と [WAV](fuyu-no-yo-cafe-smooth.wav)。

Claude と一緒に別のパソコンで作業する場合は、[Claude Cowork の準備メモ](claude-cowork-guide.md)も参照。

1. 下記の MuseScore Studio とピアノ音源を用意する。
2. `fuyu-no-yo-cafe-richer.mscz` を MuseScore で開く。音源が見つからない場合は、ミキサーの旋律・伴奏の両方に `UprightPianoKW-20220221` を割り当てる。
3. 変更は別名でローカル保存し、**ファイル → エクスポート → WAV** で試聴用に書き出す。保存時にクラウドとローカルの選択が出る場合、意図しないアップロードを避けるため保存先を確認する。
4. 前の版と聴き比べる。MIDI は演奏データであり音源を含まないため、再生環境によって音が変わる。

## 別のマシンでの準備

### MuseScore Studio

- [MuseScore Studio](https://musescore.org/) をインストールする。今回使用したのは Windows の **4.7.8**。他のOSや新しいバージョンでは画面や再生結果が異なる場合がある。
- インストーラーや初回起動時に表示される条件を確認する。今回 Muse Hub もインストールしたが、以下の SoundFont を使うために Muse Keys の取得は不要。

### ピアノ音源

- [FreePats: Upright Piano KW](https://freepats.zenvoid.org/Piano/acoustic-grand-piano.html) の **Sound bank / SF2 / 2022-02-21** を使用。公開元は **CC0 1.0** としている。
- 同ページから `UprightPianoKW-SF2-20220221.7z` を取得・展開し、`UprightPianoKW-20220221.sf2` を用意する。圧縮ファイルは約27 MiB、展開後の音源は約55 MiB。音源自体はこのリポジトリに含めていない。
- 今回使用した `.sf2` の SHA-256: `D9F5157720963671906727CA2E12B3293FD822C831BB0DE477DD1C5F3AD37108`
- [MuseScore公式手順](https://handbook.musescore.org/sound-and-playback/soundfonts)に従い、MuseScore の SoundFonts フォルダに置くか、MuseScore の画面にドラッグして追加する。Windows の既定フォルダはドキュメント内の `MuseScore4\SoundFonts`（ドキュメントが OneDrive にある環境ではその中）。
- MuseScore で **ミキサー（F10）** を開き、「サウンド」の音源名にマウスを重ねて現れる矢印から **SoundFonts → UprightPianoKW-20220221** を選ぶ。旋律と伴奏の両方に設定する。ミキサーで正しい音源が表示されているか、書き出し前に確認する。
- Muse Keys は個別ライセンスを確認できなかったため、今回取得・使用していない。

## 制作の経緯

- 気に入った参考演奏は [YouTube「文部省唱歌 冬の夜」](https://www.youtube.com/watch?v=8IHdXlL569A)。動画の音声を抽出して使わず、[楽譜](https://ja.wikipedia.org/wiki/%E5%86%AC%E3%81%AE%E5%A4%9C)を参照して旋律を MIDI に入力した。曲自体の権利と、個々の録音・編曲の権利は別に確認する。
- Suno Pro で自作の旋律 MIDI を試したところ、既存録音との一致として生成が拒否された。Suno の AI サポートは、パブリックドメイン曲の旋律は排他的権利の条件を満たさないと回答したが、この一律の解釈は利用規約から独立に確認できていない。拒否を回避する目的で形式を変えて再アップロードせず、原曲の旋律を維持するため MuseScore に切り替えた。今後 Suno を利用する場合は、その時点の規約と権利を改めて確認する。
- 2026-12-13: 最初のピアノ・ギター試作は、ピアノの音色と伴奏が単調に感じられた。FreePats 音源に切り替え、伴奏のリズムや強弱を変えたところ、単調さは改善した。
- 次に旋律にレガートのまとまりを加え、ペダルを小節途中で離す版 `smooth` を作成。この版の方が滑らかでよいという試聴結果だった。
- さらに `richer` では、**２回目だけ**伴奏に控えめな和声音を加えた。旋律と１回目の譜面は変更していない。WAVの前半60秒は `smooth` と一致し、後半は差があること、無音や音割れがないことを数値で確認した。音楽的な仕上がりは試聴して判断する。
- `smooth` と `richer` は 76 BPM、約2分22秒。両方のパートに同じ Upright Piano KW を使用。今回のスラー・ペダルは MuseScore の譜面に記載している。

## ファイル一覧

| ファイル | 内容 |
|---|---|
| `fuyu-no-yo-melody.mid` | 最初に入力した単旋律。Suno で拒否されたファイル |
| `fuyu-no-yo-preview.wav` | 旋律確認用の初期音源 |
| `fuyu-no-yo-cafe-arrangement.mid` / `.wav` | 初期のピアノ・ギター版。Windows の音源で書き出した試作 |
| `fuyu-no-yo-cafe-upright-variation.mid` | 伴奏のリズム・強弱を変えた、MuseScore に読み込む前の MIDI |
| `fuyu-no-yo-cafe-upright-variation.wav` | 上記を Upright Piano KW で鳴らした試作 |
| `fuyu-no-yo-cafe-smooth.mscz` / `.wav` | レガートと控えめなペダルを加えた版 |
| `fuyu-no-yo-cafe-richer.mscz` / `.wav` | `smooth` の２回目に和声音を追加した最新版 |

WAV ５個の合計は約165 MB。大きなファイルはクローンや Git の履歴を重くするので、今後版を増やす際は保存方法を検討する。Git LFS を使う場合は、導入・容量制限・他のマシンでのセットアップを確認してから決める。

## 利用時の確認

非営利のカフェでの使用を想定しているが、使用する曲・編曲・録音や店舗での利用について必要な権利関係はそれぞれ確認する。Suno や MuseScore.com へのアップロードはローカル保存とは別の操作であり、それぞれの条件を確認する。今回の作業では、以前の譜面が MuseScore.com にプライベート保存されている。
