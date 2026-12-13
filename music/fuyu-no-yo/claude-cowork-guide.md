# Claude と一緒に音楽制作を進めるための準備メモ

本荘さん向け。プログラムを書かずに、AI に相談しながら MuseScore Studio や Suno を使い、作業を GitHub に残すための案内です。画面の名前や料金は変わることがあります（2026年12月13日確認）。

このメモの後半は、**Claude Cowork を選んだ場合**の準備手順です。Claude に「冬の夜」の制作記録を読んでもらい、譜面のコピーを開いて、別名の音声ファイルに書き出すことを最初の目標にしています。

> Claude Cowork の画面操作は、今回 MuseScore や Suno で実際には試していません。使える機能や操作の正確さは環境によって異なります。うまく動かない場合は、Claude に画面の操作方法を聞きながら、ご自身で操作してください。

## どの環境を選ぶか：費用と使い勝手

| 選択肢 | 個人向け月額の目安 | 特徴 |
|---|---:|---|
| VS Code ＋ GitHub Copilot Free | 無料 | 利用量に制限はあるが、AI に作業を依頼するエージェント機能も試せる |
| VS Code ＋ GitHub Copilot Pro | 10米ドル | 利用枠が増える。ファイルや GitHub の変更履歴を扱いやすい |
| Claude Pro ＋ Cowork | 20米ドル | 月払いの場合。会話中心で使いやすく、アプリの画面操作も試せる |

金額は2026年12月13日の公式表示です。税・為替や利用上限に注意し、契約前に [Copilot の料金](https://github.com/features/copilot/plans) と [Claude の料金](https://claude.com/pricing) を確認してください。Suno は別契約です。Copilot で Claude のモデルを使える場合も、Claude Pro や Cowork が含まれるわけではなく、両方を契約すればそれぞれ費用がかかります。

**おすすめは、まず Copilot Free を詳しい人と一緒に試すことです。** プログラムを書く必要はなく、日本語で制作記録の説明やファイル整理を依頼できます。一方、VS Code は開発向けの画面なので、初めは慣れや支援が必要かもしれません。画面操作を中心にしたい場合は Cowork も候補ですが、MuseScore を実際に操作できるかは未検証です。Copilot 側でも画面操作が標準で使えるとは限りません。

## 1. 用意するもの

- インターネットにつながる Windows または Mac のパソコン。以下は主に Windows 向けです。
- **Claude のアカウントと有料プラン**。Cowork とデスクトップ画面の操作には Pro 以上などの対象プランが必要です。Pro は公式表示で月払いの場合、月20米ドル（税別、変更の可能性あり）。利用量の上限もあります。[料金を確認](https://claude.com/pricing)
- [Claude Desktop](https://claude.com/download) と [MuseScore Studio](https://musescore.org/)。
- ファイルを GitHub で管理する場合は、GitHub アカウントと [GitHub Desktop](https://desktop.github.com/)。
- Suno を使う場合は [Suno](https://suno.com/) のアカウント。Claude の契約とは別です。Suno の有料プランや料金は必要に応じて確認します。

料金や権限の確認、アカウントの登録、パスワードや認証コードの入力は、ご本人が行ってください。パスワードや認証コードを Claude の会話欄に入力しないでください。

## 2. Claude を準備する

1. Claude のアカウントを作り、対象の有料プランに申し込む。
2. 上記の公式サイトから Claude Desktop をインストールし、サインインする。
3. アプリで新しい会話を開く。入力欄に **Cowork** の選択肢がある場合は選ぶ。表示がない新しい画面では、そのまま作業を依頼できる。
4. 確認方法を選べる場合は、最初は **Manual / Manually approve**（手動確認）を選ぶ。画面の許可内容を読んでから承認する。「すべての確認を省略」は使わない。
5. デスクトップアプリを操作してもらう場合、**Settings → Capabilities → Computer use** の **Enable computer use** をオンにする。見当たらない場合は **Settings → System → This computer** も確認する。

初めてアプリを操作するときは、そのアプリへの許可が求められます。まずは必要なアプリだけ許可してください。画面に不明な点があれば、承認する前に Claude に説明を求めても構いません。

**注意**：アプリを一度許可すると、そのセッションでは一定時間、操作のたびに確認されるとは限りません。また、許可したアプリを通じて、作業フォルダの外のファイルも変更・削除される可能性があります。途中でおかしいと感じたら **Stop** で停止します。作業中はパソコンをスリープさせず、Claude Desktop を開いておきます。

Claude の作業や、開いたファイルは Anthropic のサーバーで処理され、画面操作のスクリーンショットも保存されることがあります。第三者の個人情報や機密資料を開いたままにせず、銀行などの重要なアプリには許可を与えないでください。[安全上の公式案内](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely)

## 3. 「冬の夜」のファイルを手元に用意する

このプロジェクトは公開されています。**読むだけなら GitHub アカウントは不要**です。

### 方法 A：まず試すだけなら、ファイルをダウンロード

1. [制作ファイルの一覧](https://github.com/freesemt/humanomics/tree/main/music/fuyu-no-yo)を開く。
2. `fuyu-no-yo-cafe-richer.mscz` を選び、ファイル画面のダウンロードボタンから保存する。`README.md` も保存し、試聴したい場合は `fuyu-no-yo-cafe-richer.wav` も同様に保存する。
3. パソコンに「冬の夜作業」など専用フォルダを作り、ダウンロードしたファイルを入れる。元の譜面は別の場所にもコピーして保管する。

この方法では、ファイルを編集しても **GitHub には自動的に反映されません**。複数のパソコンで継続する場合は、次の方法 B が便利です。

### 方法 B：GitHub Desktop でリポジトリをコピー

GitHub の「リポジトリ」は、ファイルとその変更履歴をまとめた保管場所です。「クローン」は、それを自分のパソコンにコピーすることです。

1. GitHub のアカウントを作り、GitHub Desktop をインストールしてサインインする。
2. GitHub Desktop で **File → Clone repository → URL** を開き、次の URL を入力する。

   `https://github.com/freesemt/humanomics`

3. **Local Path** で保存先を選び、**Clone** を押す。既存の作業フォルダは上書きしないよう、空いている場所を選ぶ。音声ファイルが含まれるため、ダウンロードには時間と空き容量が必要です。
4. コピーされた `humanomics` フォルダの中の `music\fuyu-no-yo` を開く。ファイルの説明は [制作記録](README.md) にあります。

**クローンしただけでは元の GitHub に書き込めません。** 元のリポジトリへの直接共有には所有者からの書き込み権限が必要です。権限がない場合でもローカルで試せます。自分の GitHub に保存したい場合は、所有者に相談するか、GitHub Desktop の案内に従って自分用のコピー（フォーク）を作ります。フォークも元が公開リポジトリなら公開されることに注意してください。

## 4. MuseScore と音源を準備する

1. [MuseScore Studio](https://musescore.org/) をインストールする。
2. 同じ音色で再生するため、[FreePats の Upright Piano KW](https://freepats.zenvoid.org/Piano/acoustic-grand-piano.html) の **Sound bank / SF2 / 2022-02-21** をダウンロード・展開する。
3. 展開した `UprightPianoKW-20220221.sf2` を MuseScore に追加し、ミキサーで旋律と伴奏の両方に割り当てる。Windows では通常、ミキサーは **F10** で開く。

音源はリポジトリに含まれません。追加方法や選択画面の詳しい説明は [制作記録の「別のマシンでの準備」](README.md#別のマシンでの準備) を参照してください。違うバージョンでは画面や音が異なる場合があります。

## 5. 最初の小さな実験

1. 方法 A または B で用意した譜面を、元を残して作業フォルダにコピーする。
2. Claude に作業フォルダだけを選んで共有する。フォルダ選択が見つからなければ、Claude に画面を確認しながら案内してもらう。
3. 次のように依頼する。

   > この作業フォルダの README を読んでから、「冬の夜」の譜面のコピーを MuseScore で開き、音源を確認してください。元のファイルは変更せず、別名で WAV に書き出してください。操作できないところは、私に一つずつ教えてください。GitHub や外部サイトへのアップロードはしないでください。

4. MuseScore へのアクセス許可が表示されたら、内容を確認して承認する。音源がない場合は手順 4 を見直す。
5. 完了後、別名で保存されたファイルがフォルダにあるか確認し、自分で再生して元の版と聴き比べる。

MuseScore が操作対象外だったり、音源選択や書き出しに失敗したりする可能性があります。その場合は「画面の指示だけを一つずつ出してください」と頼み、ご自身で進めてください。音楽としての良し悪しは、Claude の説明だけでなくご自身の試聴で判断します。

## 6. Suno を試す

Claude Desktop の内蔵ブラウザでは、Claude がサイトを読み、クリックや入力を行えます。Claude in Chrome を使う方法もありますが、まずは追加インストールのない内蔵ブラウザで十分です。[ブラウザ機能の公式説明](https://support.claude.com/en/articles/16607400-use-the-built-in-browser-in-claude-cowork)

1. Claude に「内蔵ブラウザで Suno を開いて、画面の使い方を教えてください。生成やアップロードはまだしないでください」と依頼する。
2. 初めてサイトを操作する際は、許可内容を確認する。必要な場合は **ご自身で** Suno にログインする。内蔵ブラウザは普段のブラウザと別なので、ログインが必要なことがあります。ログイン情報の一括取り込みは不要です。
3. 曲を生成する前やファイルをアップロードする前に、目的、権利、Suno の最新の規約と料金を確認する。

「冬の夜」の試作 MIDI は Suno に拒否された経緯があります。**形式を変えて拒否を回避する目的で再アップロードしないでください。** 詳細は [制作記録](README.md#制作の経緯) を参照してください。

## 7. GitHub に作業を残すとき

**GitHub の閲覧・共有と、Claude の GitHub 直接連携は別です。** はじめは GitHub Desktop をご自身で操作して保存・共有する方法をおすすめします。Claude は共有した作業フォルダのファイル整理を手伝えますが、GitHub への変更反映まで、この環境と同じように自動実行できるとは限りません。

方法 B でクローンした場合：

1. 作業前に GitHub Desktop で対象リポジトリを選び、**Fetch origin**、更新があれば **Pull origin** で最新の状態を取り込む。未保存の変更や衝突がある場合は無理に進めず、内容を確認して相談する。
2. 譜面や作業メモを編集し、保存する。複数の人が同じファイルを同時に編集しないよう、あらかじめ声を掛け合う。
3. GitHub Desktop の **Changes** で変更されたファイルを確認する。譜面や音声は画面上で差分を読み取れないため、MuseScore や音声プレーヤーでも確認する。公開したくない情報が入っていないか確認する。
4. 変更を残す場合、短い説明を入力し **Commit** する。これはパソコン上に履歴を保存する操作で、まだ GitHub には送られません。
5. 共有先と公開範囲、権限を確認し、問題なければ **Push origin** を押す。フォークを求められた場合は内容を確認してから選択する。元のリポジトリに取り込んでもらうには、別途プルリクエスト（変更の提案）が必要です。
6. 別のパソコンでは同じ共有先をクローンし、以後、作業前に更新を取り込む。WAV はサイズが大きく履歴も重くなるため、保存する版を相談する。

公開リポジトリに送ると、誰でも取得できます。後で削除しても履歴やコピーに残る可能性があります。Claude に「ファイルの変更点を説明して。まだ commit や push はしないで」と頼み、ご本人が確認してから共有するのが安全です。

### Claude から GitHub を直接使う方法について

ブラウザ経由で公開ページを読む・画面を操作する方法や、GitHub の **MCP** という接続機能を使う方法はあります。ただし、GitHub が公開する [Claude 向け設定案内](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-claude.md) には Claude Desktop での認証・設定上の制約や互換性についての注意があり、Anthropic の[接続案内](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)でも、クラウドの Cowork とローカル MCP は区別されています。この組み合わせは未検証のため、**今すぐの必須設定にはしません**。必要になったら対応状況とアクセス権限を一緒に確認しましょう。

## 参考

- [Claude Cowork の始め方](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)
- [Claude にパソコンを操作させる方法](https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork)
- [GitHub Desktop でのクローンとフォーク](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop)
- [「冬の夜」制作記録・音源設定](README.md)
