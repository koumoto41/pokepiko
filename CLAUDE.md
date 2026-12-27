# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

ポケピコ：5歳児と保護者向けの、iOS 専用 Flutter クイズアプリ（個人用・App Store には出さない）。
データは PokéAPI（https://pokeapi.co）から取り、自前のサーバーは使わない。主に iPhone SE（第3世代、375×667pt）で遊ぶ。

## ユーザーとのやりとり

- 回答・説明は日本語で書く。ユーザーは Flutter を勉強中なので、コードのコメントは日本語で要点だけ入れる。
- ターミナルで実行してもらうコマンドは、1行に1つずつ、そのままコピペできる形で書く。
- `main` で直接作業しない。機能ごとにブランチを作る。コミット・push はユーザーに頼まれたときだけ。
- `gh` は入っていない。プルリクエストは、push 後に出る URL からユーザーがブラウザで作る（タイトルと説明文を用意して渡す）。
- ユーザーが IDE や GitHub でブランチを切りかえたり、PR をマージしたりすることがある。ファイルが急に古い内容に戻ったら、まず `git branch --show-current` と `git reflog` で状況を確かめ、勝手に戻さずユーザーに確認する。

## コマンド

```
flutter analyze                       # 解析（警告ゼロを保つ）
dart format lib test integration_test # 整形
flutter test                          # 全テスト（数秒で終わる）
flutter test test/quiz_controller_test.dart                       # 1ファイルだけ
flutter test test/quiz_controller_test.dart --plain-name "時間切れ" # 名前で1件だけ
flutter build ios --simulator --debug # シミュレーター向けビルドの確認
```

シミュレーター（Xcode 27 では Simulator.app が廃止され DeviceHub.app になった。`open -a Simulator` は使えない）：

```
xcrun simctl boot "iPhone 18 Pro"
open -a /Applications/Xcode.app/Contents/Applications/DeviceHub.app
flutter run
```

iPhone SE（第3世代）のシミュレーターは ID `B0AA6DCC-29B3-4D75-BE70-111FF69E85A0`。

### 実機サイズのスクリーンショットで確認する

`flutter test` のフォントは本物ではないので、見た目の確認はシミュレーターで自動操作して撮る：

```
SCREENSHOT_DIR=<保存先> flutter drive --driver=test_driver/integration_test.dart --target=integration_test/screenshot_test.dart -d B0AA6DCC-29B3-4D75-BE70-111FF69E85A0
```

- `integration_test/screenshot_*_test.dart` がある（なまえクイズ・タイプクイズ・あいしょうクイズ・図鑑・進化のお祝い・全問正解・タイトル・でんせつ・タイプの相性・図鑑かんせい・メガシンカ）。本物の PokéAPI を使う。
- 大きい画面の確認は iPhone 18 Pro Max（ID `1D0DE787-1E81-4FF4-9346-47D35B2959A6`）。ユーザーが iPhone 18 Pro を使っていることがあるので、そちらでは撮らない。
- 音が鳴るかは聞けないので、`AudioPlayer` で `AssetSource` を再生して `state == playing` と長さ（`getDuration`）を確かめる。鳴き声は `SoLoud` で `loadFile` → `play` して確かめる。
- 初回ビルドは数分かかるので、バックグラウンドで実行してログをファイルに残す。
- `flutter drive` は終了時にシミュレーターからアプリを削除する。ただし shared_preferences の保存データ（設定・ハイスコア・図鑑の記録など）は、次の実行に残ることがある。まっさらな状態を前提にしたテストを書かない。
- 画面の切りかわりアニメーション中のタップは無視されるので、遷移のあとは `wait` を入れてから押す。
- 終わるときは、BGM を `stopBgm()` してから `pumpWidget(SizedBox())` で画面を片づける。鳴り続ける BGM（audioplayers の再生位置の見張り）や動き続けるアニメーションが残ると「An animation is still running」で失敗する。
- 一覧の下のほうなど画面に出ていないものは見つからない。`dragUntilVisible` で見えるところまで動かしてから押す。

## アーキテクチャ

状態管理は Riverpod（`flutter_riverpod` 3.x、コード生成なし、手書きの `Notifier` / `AsyncNotifier`）。
`lib/` は「models（データの形）→ data（取得・保存）→ providers（状態）→ screens（表示）」の層に分かれ、画面は状態を表示してタップを渡すだけにする。

### import

`package:flutter/material.dart` は非推奨（Flutter 3.47 以降）。代わりに `package:material_ui/material_ui.dart` を使う。

### クイズの種類

`QuizSettings`（`lib/models/quiz_settings.dart`）の組み合わせで遊ぶクイズが決まる：

- `QuizKind`（なまえ／タイプ／でんせつ／あいしょう）＋ `TypeDirection`（ポケモン→タイプ／タイプ→ポケモン）→ `QuizVariant`（5種類）
- でんせつクイズは、伝説・幻だけのなまえクイズ。世代の選択に関係なく全世代の伝説・幻から出す（第1世代だけだと5匹しかいないため）。
- あいしょうクイズは、2匹を「VS」で並べて、タイプの相性で勝つほうを選ぶ。判定は `lib/models/matchup.dart` の `Matchup`：自分のタイプのわざで攻撃し、2タイプの相手は倍率をかけ算する。「相手にばつぐん（2倍以上）で、相手からはばつぐんを受けない」ほうが勝ち。はっきりしない組み合わせは出さない。答えたあと「みずは ほのおに つよい」と理由を出す（`Question.reason`）。タイプは絵の左上に小さく出す（シルエットのときも答える前から出す）。
- `QuizMode`：画像の見せかた（イラスト／ドット／シルエット）。どのクイズでも使う
- `generations`：出題する世代（`Generation.all` に図鑑番号の範囲を固定で持つ）

`Question`（`lib/models/question.dart`）は、すべてのクイズを1つの形で表す。選択肢は `pokemonChoices` か `typeChoices` のどちらかで、正解は `correctIndex`、回答は「何番目の選択肢か」（`QuizController.answer(int)`）で受け取る。

### 出題の流れ（`lib/providers/quiz_controller.dart`）

- `quizControllerProvider` は autoDispose。クイズ画面を閉じると状態が捨てられ、開くたびに新しいゲームになる。設定は `build` で1回だけ `ref.read` する。
- 10問・1問30秒・回答の1秒後に次へ。考えている間に次の問題を先に作っておく（`_nextQuestion`）。
- `_gameId` で古いゲームの非同期処理を無視する（`retry` → `invalidateSelf` のときに2ゲームが同時に進まないように）。
- ポケモン選びは `_pickPokemon` に集約している。オンラインなら画像をその場で保存し、通信に失敗したらそのゲーム中は `_offline = true` にして、保存済みのポケモンだけで出題する。
- タイプクイズでは、正解が1つだけになるように選ぶ：2タイプのポケモンはタイプを片方だけ選択肢に入れる。タイプ→ポケモンでは、はずれにそのタイプを持たないポケモンを選ぶ。
- あいしょうクイズでは、1匹目を選んでから勝ち負けがはっきりする相手を探す。見つからない1匹目（ノーマルだけ など）なら、1匹目を選び直す（`_pickPokemon` の失敗をオフライン扱いにしないため）。

### データ取得とキャッシュ（`lib/data/`）

- `PokeApiClient`：名前は `/pokemon-species/{id}` の `ja-hrkt`。API は言語コードの大文字小文字を変えたことがあるので、小文字にそろえて比べる。画像 URL とタイプは `/pokemon/{id}`。タイプは `PokeType`（18種類、`stellar` などは除外）に変換する。
- `CacheStore`：Application Support の `cache/pokemon/{id}.json` と `cache/images/` に保存する（OS に消されない場所）。書き込みは一時ファイルから rename。
- `PokemonRepository`：保存済みならそれを使い、無ければ API から取って保存する。同じものを同時に頼まれたら、1回のダウンロードを使い回す。
- 設定画面のいちばん下（保護者向け）に、全国図鑑ぜんぶの「ダウンロード」（保存済みはとばす）がある。全部保存済みになると「さいダウンロード」に切りかわる。さいダウンロードは全部の名前・タイプ・図鑑データを API から取り直して上書きする（`refresh: true`）。画像は変わらないので、無いものだけ取る。取り直しに失敗したら古いデータが残る。API 側のデータが増えた・直ったとき（第9世代の説明文が後から入った など）に使う。
- 保存する JSON の形を変えるときは、古いデータを読めるようにする。今は `Pokemon.fromJson` が `types` の無い古いデータで `FormatException` を投げ、`readPokemon` が null を返して取り直す（画像は取り直さない）。
- 画像は必ず `CachedImage`（`lib/screens/widgets/cached_image.dart`）で表示する。`Image.network` を使うとオフラインで表示できない。

### 保存する設定・記録（shared_preferences の `SharedPreferencesAsync`）

- `SettingsStore`：前回の設定。`main()` で `runApp` の前に読み、`initialSettingsProvider` を override して渡す。知らない値は既定値に戻す。
- `HighScoreStore`：`(QuizVariant, QuizMode)` ごとの最高点（キー `score.<variant>.<mode>`）。以前は正解数を `highScore.〜` に保存していたが、点数とは比べられないので読まない（0点から集め直し）。
- 点数の計算は `lib/models/score.dart` の `Score` にまとめている：正解100点＋はやさ（残り秒数×10、最大300）＋れんぞく（(連続数−1)×20、最大100）、全問正解でパーフェクト500点。最高点は5200点。`QuizState` が `score` / `streak` / `lastPoints` を持ち、正解すると `PointsPopup` で「+点数」を出す。結果画面の星・メッセージ・曲は、点数ではなく正解数で決める。

### 図鑑（`lib/screens/zukan_screen.dart`, `zukan_detail_screen.dart`）

- 図鑑に入る（「みつけた」になる）のは、画像の見せかたがシルエットのクイズで正解したときだけ（`QuizController._collects`）。記録は `CollectionStore`（キー `collection.silhouette`）。以前のキー `collection.found` は読むときに消す。
- 図鑑データ（分類・説明文・高さ・重さ・鳴き声 URL・進化）は `DexEntry`。`cache/dex/{id}.json` にクイズ用とは別に保存する。正解したときと、設定画面の一括ダウンロードのときに `downloadDex` で保存しておき、オフラインでも見られるようにする。
- 第9世代の日本語の説明文は、PokéAPI に後から入った（2026年12月に確認）。それより前に保存したデータは説明文が null のままなので、さいダウンロードで取り直す。null のときは「せつめいは まだ ないよ」。説明文は「ひらがな（ja-hrkt）／かんじ（ja）」を切りかえられ、`QuizSettings.dexKanji` に保存する。
- 進化は段階ごとの図鑑番号（`[[172], [25], [26]]`。枝分かれは同じ段に並べる）。`PokeApiClient` は進化のつながりを URL ごとに使い回す。
- ある世代のポケモンが全員みつかったら（図鑑がうまったら）、全画面の `DexCompleteScreen`（`lib/screens/dex_complete_screen.dart`）でお祝いする。いちばん豪華なファンファーレ（`se/dex_complete.wav`）と花火・回る金色の光。全世代がうまったら「ぜんこく ずかん かんせい」。出すのは、図鑑に増えたゲームの結果画面（伝説・幻のお祝いを閉じたあと）と、図鑑を開いたとき（進化の仲間のお祝いのあと）。お知らせ済みは `collection.announcedGenerations` に記録し、同じ世代は1回だけ（`takeNewlyCompletedGenerations`）。光と花火が動き続けるので、テストでは `pumpAndSettle` を使わない。
- 進化の仲間（2匹以上）が全員みつかったら、図鑑を開いたときにお祝いする（`completedFamiliesProvider` → `takeNewlyCompletedFamilies`）。判定は保存済みの図鑑データだけを使う（`cachedDexEntry`。オフラインで遅くならないように）。お知らせ済みは `collection.announcedFamilies` に記録し、同じ仲間は1回だけ。
- 鳴き声は PokéAPI では OGG（一部は拡張子が .ogg で中身が MP3）。iOS の標準機能（audioplayers）では OGG を再生できないので、鳴き声だけ `flutter_soloud`（5.2.2 に固定）の `CryPlayer` で鳴らす。

### 伝説・幻（`lib/models/legendary.dart`）

- どのポケモンが伝説（71匹）・幻（23匹）かは、`tool/make_legendary_list.py` が PokéAPI の `is_legendary` / `is_mythical` から作った一覧をアプリに持っている（オフラインでも使え、保存データの取り直しもいらない）。新しいポケモンが増えたら作り直す。PokéAPI は Python の標準の User-Agent だと 403 を返すので、スクリプトでは名前をつけている。
- 図鑑では、みつけた伝説・幻に `SpecialBadge`（でんせつ＝金色、まぼろし＝むらさき）をつける。
- シルエットのクイズで伝説・幻をはじめて見つけたら、結果画面を開いて1.5秒後に `LegendaryFoundDialog` でお祝いする（でんせつクイズで全問正解すると、一度に10匹見つけることもある）。

### メガシンカ（`lib/models/mega.dart`）

- 図鑑のくわしいページに「メガシンカ」の欄を出す（すがたが1つなら大きく、X・Y など2つ以上なら横に並べる）。
- メガシンカの名前・タイプ・番号（10000番台）は、`tool/make_mega_list.py` が PokéAPI の `/pokemon`（名前に `-mega`）と `/pokemon-form`（`is_mega`・`form_names` の `ja-hrkt`）から作った一覧をアプリに持っている。名前の全角のＸ・Ｙ・Ｚは半角にそろえる。新しいメガシンカが増えたら作り直す。
- ニャオニクス（オス・メス）・マギアナ・シャリタツは、API の日本語名が同じなので、同じ名前のすがたが並ぶ（絵はちがう）。
- 絵は `PokeApiClient.artworkUrl(メガシンカの番号)`。`downloadDex` で図鑑データといっしょに保存し、オフラインでも見られるようにする。

### タイプの相性（`lib/screens/type_chart_screen.dart`, `lib/models/type_chart.dart`）

- タイトル画面の「タイプ」から開く。「えらんで みる」（タイプを1つ選ぶと、こうげき・うけるの相手を倍率ごとに出す。子ども向け）と「ひょう」（たて＝こうげきする わざ、よこ＝うける ポケモンの 18×18。保護者向け）の2つのタブ。
- 相性は `tool/make_type_chart.py` が PokéAPI の `/type/{name}` の `damage_relations`（中身は `{name, url}`）から作った一覧をアプリに持っている。書いていない組み合わせは1倍。相性が変わったら作り直す。

### 結果画面（`lib/screens/result_screen.dart`）

- `ResultRank`（全問／8割以上／5割以上／それ以外）が、星の数・ほめ言葉・鳴らす曲をまとめて持つ。星は最低でも1つ、0〜4問の曲も悲しくしない。
- 曲は `SoundService.playJingle` で1回だけ鳴らす（BGM とは別の再生係）。`playBgm` のときに止まるので、ほかの画面に移ると止まる。
- 全問正解のときだけ、`Celebration`（花火と風船、`CustomPainter`、約8秒）を重ねる。`IgnorePointer` で下のボタンは押せる。

### 画面と音

- 画面遷移：タイトル → 設定 → クイズ → 結果（→ 図鑑かんせい）、タイトル → 図鑑（→ 図鑑かんせい）→ くわしいページ、タイトル → タイプの相性。ルートには `RouteNames` の名前をつける。BGM は各画面ではなく `BgmNavigatorObserver` が、一番上のルート名から切りかえる（ダイアログは無視）。新しい画面を追加したら名前と BGM の対応を足す。
- BGM：タイトルは `Bgm.home`（昔の携帯ゲーム機風）、設定は `Bgm.title`（メニュー）、クイズは `Bgm.quiz`、図鑑は `Bgm.zukan`（オルゴールのワルツ）、タイプの相性は `Bgm.battle`（バトル風のかっこいい曲）、結果画面と図鑑かんせいの おめでとう画面は BGM なし。
- タイトル画面は、図鑑でみつけたポケモン（0匹なら設定画面の代表9匹）から主役を1匹選び（押すと別のポケモンに入れかわる）、背景にシルエットを漂わせる（`lib/screens/widgets/title_decorations.dart`）。ずっと動き続けるので、テストでは `pumpAndSettle` を使わない。
- 音は iPhone のマナーモード（サイレントスイッチ）に従う：`main()` で `SoundService.followSilentSwitch()` を呼び、audioplayers 全体を `respectSilence`（`ambient`）にしている。audioplayers は何もしないと `playback`（マナーモードでも鳴る）になる。`flutter_soloud` は音の設定をアプリに任せる作りなので、鳴き声もこれに従う。シミュレーターにはスイッチがないので、鳴らないことは実機で確かめる。
- 動きのある演出は、iPhone の「動きを減らす」（`MediaQuery.disableAnimationsOf`）のときは出さない・止める。
- 効果音・BGM は `tool/make_sounds.py` で合成したオリジナル音源（`assets/`）。公式の曲をまねない。作り直したら、既存の音が変わっていないことを `cmp` で確かめ、新しい音は音割れ・途切れ・つなぎ目を数字で確かめる（聞けないため）。アプリアイコンは `tool/make_icon.py` で描いた 1024px を `sips` で各サイズに縮小したもの。公式の素材は使わない。
- 色・ボタンの形は `lib/app_theme.dart` にまとめている。
- iPhone SE 対応：縦が短い画面では `context.isCompactHeight` でボタンや余白を小さくする。文字の拡大は 1.2 倍までに制限している（`main.dart` の `builder`）。画面を変えたら SE サイズで切れていないか確かめる。
- 子ども向けなので、画面の文言はひらがな中心にする。ポケモン名はカタカナ。

## テスト

- `test/flutter_test_config.dart` が全テストで shared_preferences をメモリ上のものに差し替える。
- 通信・ファイルを使うものは Provider を override して偽物に差し替える（`test/fakes.dart` の `FakePokemonRepository`。図鑑番号から決まった名前・タイプ・図鑑データ（番号 n は n → n+1 に進化）を作り、`online` / `saved` / `savedImages` / `savedDex` でオフラインを再現できる）。
- 音を鳴らす画面のテストは `soundServiceProvider` を `FakeSoundService`（`test/bgm_observer_test.dart`）に差し替える。本物の audioplayers はテストでは動かない。
- 本物の PokéAPI と同じ形の返事は `test/api_fixtures.dart` にまとめている。
- タイマーを含むテストは `testWidgets` の中で書くと時間がにせものになり、`tester.pump(Duration)` で30秒も一瞬で進められる。テストの最後に `container.dispose()` してタイマーを止める。
- `test/screens_layout_test.dart` は iPhone SE と大きい iPhone の2サイズで、各画面がはみ出さないことを確かめる。
