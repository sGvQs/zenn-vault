# Zenn 記事ネタ棚卸し(Wiki)

調査日: 2026-12-04 / 対象: `~/Vaults/ai/wiki/`(以下のパスはここからの相対)

## 読み方と前提

- 読んだ範囲: `concepts/` 66ページの本文、`entities/`、`syntheses/`、`inbox.md`、`README.md`、`index.md`、対のない `sources/`(daily、移行記録、棚卸し、設計 v1〜v3)。
- `concepts/` と同名の `sources/` 31ページは、本文の行がすべて含まれることを機械比較で確認した(差は原本ラッパーの行)。このため本文は `concepts/` 側で読み、元ページ欄も `concepts/` を挙げる。
- `concepts/` の frontmatter は、読むときに除いた。
- `inbox.md` は見出しと説明1行だけで、ネタの記録はない。
- 数値や結果は Wiki の記載のままで、実機や git では確認していない。
- **帰属は記録の書き方からの判定。** 作業の実施者が書かれていないページが多い。B の多くは「本人の判断+実施者は AI または不明」で、書く前に本人の確認が要る。
- 「逐語」は、本人の言葉がかぎ括弧で残っているもの。それ以外の「本人の所感・判断」は要約。

---

## ネタ一覧

### 1. ローカル LLM に予定登録の手順を守らせるのをやめて、直通コマンドにした話
- 元ページ: `concepts/calendar-registration-design-and-measurements.md`、`concepts/direct-commands-image-gen-safeguard-restart-guard.md`、`concepts/n8n-fully-retired-design-principles-artist.md`、`concepts/current-state-and-open-items-1123.md`
- 記録の範囲: 構成、失敗の具体例(spawn 省略、偽の「登録しました」、「はい」の再 spawn 5回、内容の捏造)、指示文の追加で直らなかった経過、plugin `direct-route` の導入と実機成功、コミット ID。測定は各10回で、道具3個→20個で正しい登録 7/10→2/10、日付表の導入で 3/10→9/10。測定の後始末で本物の予定を消した事故もある。
- 帰属: **B**
- 足りないもの: plugin の実装コード、本人の逐語(所感は要約のみ)、直通化後の長期結果。事故の操作主体は記録なし。測定は小標本で、ページ自身が因果を断定していない。
- 優先度: **高** — 失敗、測定、構造的な解決がそろっている。

### 2. 埋め込みモデルがチャットモデルを追い出して応答が25秒超になった話
- 元ページ: `concepts/bge-m3-stop-and-introduction-investigation.md`、`concepts/two-models-resident-bge-m3-restored-qwen35-9b-unified.md`、`concepts/openclaw-config-behavior-five-findings.md`、`concepts/current-state-for-new-claude-code-session-1112.md`
- 記録の範囲: `OLLAMA_MAX_LOADED_MODELS=1` での追い出し、約25〜37秒と常駐時2.6秒、FTS のみへの切替と失ったもの(5回中3回成功)、`2` への変更と bge-m3 復帰、日本語クエリ8本の埋め込み比較(bge-m3 8/8、nomic 6/8)、戻し方。
- 帰属: **B**(「止める」の判断は本人、逐語)
- 足りないもの: 11/14 の「差なし」と 11/19 の結果の食い違いの理由(未確認)。再ロード時間もページ間で幅がある(`gemma-unification-…` は約1.5〜2.3秒で寄与は小さいとする)ため、遅延の原因の書き方は要整理。本人の感想。
- 優先度: **高** — 症状、数値、対処、復帰まで追える。

### 3. モデルを大きいものに統一したら挨拶が26秒になり、戻した話(prefill の切り分け)
- 元ページ: `concepts/all-roles-unified-gemma4-12b-mlx-1119.md`、`concepts/gemma-unification-reverted-latency-restart-recovery.md`、`concepts/local-model-benchmark-qwen-gemma-gptoss.md`
- 記録の範囲: 3モデルのベンチ表、切替内容、26秒対2.7秒、約1.39万トークン・キャッシュ8,192・prefill 約23〜24秒の計測、`docker restart` が詰まった原因と復旧。
- 帰属: **B**(「戻す」は本人、逐語)
- 足りないもの: キャッシュが 8,192 で切れる原因、入力削減の効果(未実施)。ベンチは母数が小さく、長文はダミー。
- 優先度: **高** — 「ベンチの速度と実運用の速度が違う」という筋が立つ(この解釈はページ上も推測)。

### 4. 30B 級モデルで全エージェントを置き換えて、1日たたずに戻した話
- 元ページ: `concepts/muse-glimmer-30b-mlx-test-and-open-items.md`
- 記録の範囲: 合成メール5通の比較(5/5 対 4/5、2〜4倍遅い)、全面切替の範囲、挨拶約60〜65秒、prefill 約85%、本人の判断、rollback スクリプトが使えなかった反省、15GB 以下の候補調査。
- 帰属: **B**(本人の評価「動いたが遅すぎる」がかぎ括弧で残る。逐語かは要確認)
- 足りないもの: 本人の動機と感想の詳細、元モデルの情報(未確認)。
- 優先度: **中** — 本人の動機が見えるが、ネタ3と内容が近く、統合も可。

### 5. ローカル LLM の「作成しました」は信用できない: 5モデルの比較
- 元ページ: `concepts/engineer-role-local-model-comparison.md`
- 記録の範囲: 5モデルの成功回数、偽の完了報告の事例、swap、結論(直接起動し、実ファイルで完了判定)。環境は OpenClaw 2026.9.7、32GB。
- 帰属: **B**(試験の実施者は記録なし。AI が実施していた場合は C 寄り)
- 足りないもの: 試験タスクの内容と手順、ログ、本人の関与と感想。
- 優先度: **高** — 表がそのまま記事の中心になる。ただし帰属の確認が先。

### 6. 合格 9/53 と 32/48: thinking の設定とローカルモデル選び
- 元ページ: `concepts/all-models-unified-gemma4-12b-mlx-1121.md`
- 記録の範囲: qwen 9b・gemma4・bonsai の合格数、think low で本文が空になる失敗(37/53 対 2/48)、採用判断、本人の暫定所感、戻し方。
- 帰属: **B**
- 足りないもの: 試験項目の中身、条件の揃い方(分母が53と48で違う)、thinking off の精度(未測定)、「今週使ってから」の最終判断(記録なし)。
- 優先度: **中** — 数値は強いが、試験内容がないと再現性を示せない。

### 7. Ollama の context 長とメモリ: 呼び出しごとの `num_ctx` で再ロードが起きる
- 元ページ: `concepts/ollama-memory-context-and-auto-release-before-image-gen.md`、`concepts/direct-commands-image-gen-safeguard-restart-guard.md`
- 記録の範囲: 既定 65536 の出所、再ロードの条件、統一の対策、重み約7.65GB が実行時約14〜16.7GB、古い配置コピーが原因の再読込、画像生成前の自動 unload。
- 帰属: **B**(swap の説明の訂正は AI 側の記述と読めるため、書き分けが必要)
- 足りないもの: 自動 unload の実機確認(未了)、対策後の効果測定。
- 優先度: **中** — 実用的だが、一部が未検証。

### 8. Ollama が黙って止まるので、監視と自動再起動を作った話
- 元ページ: `concepts/ollama-outage-20261110-investigation.md`、`concepts/ollama-generation-stall-and-watchdog.md`
- 記録の範囲: 2回の停止(11/10、11/17)の状況、swap の値、監視の仕組みと安全装置、12回連続の正常動作、セッション固着の障害。
- 帰属: **B**
- 足りないもの: 原因(推測のまま)、実際の停止を監視が復旧した記録(記録なし)。監視は n8n 版の記録で、その後 OpenClaw cron へ移行済み。
- 優先度: **中** — 原因未確定と明記すれば書ける。

### 9. macOS の launchd と TCC に何度も止められた記録
- 元ページ: `concepts/current-state-for-new-claude-code-session-1112.md`、`concepts/self-development-safety-net-ai-workspace-git.md`、`concepts/local-report-registration-heartbeat-minimized.md`、`sources/pre-migration-inventory.md`
- 記録の範囲: exit 126 の原因と配置換え、`~/Documents` への git 操作の拒否と専用シェルコピーへの FDA 付与、`/usr/bin/python3` では権限が効かない件、SSH から読めない件、Docker Desktop の bundle id 違いで夜間に 01:00〜08:16 停止した件。
- 帰属: **B**(FDA 付与の承認は本人。切り分けの実施者は多くが記録なし)
- 足りないもの: エラーログの原文、macOS のバージョンごとの確認、本人の体験談。FDA 付与はセキュリティ上の注意書きが必要。
- 優先度: **高** — 他の人が踏みやすい問題で、症状と対処が具体的。

### 10. AI に広い権限を渡す前に、戻せる Git の安全網を作る
- 元ページ: `concepts/self-development-safety-net-ai-workspace-git.md`、`syntheses/n8n-importer-host-implementation-record.md`
- 記録の範囲: L1/L2/L3 の権限段階、コンテナから見えない git ディレクトリ、10分ごとの自動コミットと秘密パターン検出の中止、取り込み役の拒否リストと承認の設計上の穴。
- 帰属: **B**(方針は本人承認)
- 足りないもの: 実際に巻き戻して役立った事例(テストファイルでの確認のみ)、承認機構(未実装)。
- 優先度: **高** — 設計意図が明確で、関心の高い題材。

### 11. 子エージェントの権限は親との積集合だった
- 元ページ: `concepts/openclaw-config-behavior-five-findings.md`、`concepts/openclaw-okf-write-orc-drafts-itself.md`、`concepts/n8n-fully-retired-design-principles-artist.md`
- 記録の範囲: 親の deny で子が「No callable tools remain」になる事例、書き込み担当を分けられない制約、11/23 の実験での確認。
- 帰属: **B**
- 足りないもの: 設定例、公式仕様との照合、版の更新後も同じか(確認は 2026.9.7 などの時点)。
- 優先度: **中** — 短い記事向き。対象製品の利用者に限られる。

### 12. 増やしたエージェントを6役から4役に戻した判断
- 元ページ: `concepts/current-state-for-new-claude-code-session-1112.md`(「4役構成への復帰」前後)
- 記録の範囲: 6役の構成、複雑化と誤起動、削除範囲、復元できないもの、委任先の振り分けルール。**本人の指示が逐語で残る**(「実態も全て消して、残すことは許さない。…」)。
- 帰属: **A**
- 足りないもの: 6役を作った狙い、戻した後の効果、本人の振り返り。
- 優先度: **中** — 一人称で書ける数少ない技術ネタだが、結果の記録が薄い。

### 13. ローカルエージェントが起こした事故: QA 結果の幻覚上書きと偽の完了
- 元ページ: `concepts/current-state-for-new-claude-code-session-1112.md`
- 記録の範囲: 幻覚内容で当日の QA 結果を失った事故、予定時刻の9時間ずれ、権限外の依頼への「完了」、同一 edit の暴走、事後検査と指示文の対策。
- 帰属: **C**(AI の失敗が中心。試験の実施も本人とは読めない)
- 足りないもの: ログ、対策後に再発したかの確認、本人の受け止め。
- 優先度: **中** — AI 側の記録と明示すれば教訓になる。ネタ1・5の補足にも使える。

### 14. AI が公式の方式を調べずに設計を勧めた話
- 元ページ: `concepts/harness-flaw-design-advice-without-official-method.md`、`concepts/nightly-okf-record-job-0700-writer-only.md`
- 記録の範囲: 経緯、本人の指摘(要約)、docs で検証した結果3点、改善案。
- 帰属: **C**
- 足りないもの: 改善策の実施と効果(未決)、指摘の逐語。
- 優先度: **低** — 仕組みが未実装で、結末がない。

### 15. n8n と OpenClaw の役割分担を決めて、17日後に n8n を全廃した
- 元ページ: `concepts/scheduled-jobs-n8n-chat-openclaw-split.md`、`concepts/n8n-seven-workflows-overview.md`、`concepts/n8n-decommission-plan-1121.md`、`concepts/n8n-fully-retired-design-principles-artist.md`
- 記録の範囲: 11/06 の分担決定、ワークフロー一覧、移行段階、11/23 の全廃と設計原則(読むのは AI、書き込みや無人通知はスクリプト)。
- 帰属: **B**
- 足りないもの: **方針を変えた理由(記録なし)**、本人の発言、移行後の運用結果。
- 優先度: **中** — 理由が補えれば高。

### 16. 天気通知を LLM の Web 検索から決定的スクリプトに変えた
- 元ページ: `concepts/weather-daily-jma-json-deterministic-script.md`、`syntheses/weather-notification-system-change-1119.md`、`sources/daily-2026-11-19.md`
- 記録の範囲: 失敗原因(レート制限 / CAPTCHA)、気象庁 JSON の URL、temps 配列の落とし穴、アメダスでの最低気温の補完、表示仕様、selftest、戻し方。
- 帰属: **B**(表示と補完は本人承認)
- 足りないもの: スマホ表示の目視確認、11時・17時発表の実データ、スクリプト本体。
- 優先度: **高** — 小さく完結し、公開情報だけで書ける。

### 17. Docker 内のゲートウェイに、iPhone から Tailscale Serve でつなぐ
- 元ページ: `concepts/iphone-tailscale-openclaw-pairing.md`
- 記録の範囲: 前提設定、コマンド、`trustedProxies` の理由、失敗時の対処、端末紛失時の手順。
- 帰属: **B**(手順書で、作成者は記録なし)
- 足りないもの: 実際に試した経過とつまずき、現行版での再確認。
- 優先度: **中** — 手順は完成しているが、体験の記録がない。

### 18. クラウドの AI から Tailscale + SSH 1経路で自宅 Mac を使う
- 元ページ: `concepts/mac-mini-orchestrator-environment-1126.md`
- 記録の範囲: 接続構成、待ち受けを開かない理由、アクセス取り消し手順、状態判定の考え方、役割分担。
- 帰属: **B**
- 足りないもの: 構築手順、つまずき、ACL(任意とだけあり、設定の記録なし)。公開時は構成情報の伏せ方の検討が必要。
- 優先度: **中** — 関心は高そうだが、記録が概要止まり。

### 19. ComfyUI をチャットから呼ぶ: 3モデル同時出力と img2img の調整
- 元ページ: `concepts/current-state-for-new-claude-code-session-1112.md`、`concepts/direct-commands-image-gen-safeguard-restart-guard.md`、`concepts/current-state-and-open-items-1123.md`
- 記録の範囲: ホスト直接起動の理由、SSRF ガード、所要時間、denoise の 0.75→0.55→モデル別、プロンプト英語化、生成の遅延と誤報。
- 帰属: **B**(Telegram 確認と一部の決定は本人)
- 足りないもの: 掲載できる画像の選定、最終的な画質評価、モデルのライセンス再確認(未実施)。
- 優先度: **中** — 分量はあるが、未確認事項が多い。

### 20. メール抽出をローカル LLM でやる: 注入対策と失敗の切り分け
- 元ページ: `concepts/gmail-integration-design-and-status.md`、`concepts/muse-glimmer-30b-mlx-test-and-open-items.md`
- 記録の範囲: 保存項目の線引き、固定スキーマと権限なしの設計、60件中の保存28、timeout 31件の原因と `batchInterval`、注入テストで qwen が従った例。
- 帰属: **B**
- 足りないもの: 抽出精度の正解照合、本番運用(未活性。その後 n8n は全廃)。OAuth が広い権限のままである点は、書くなら扱いの検討が必要。
- 優先度: **中** — 題材はよいが、完成していない。

### 21. gitignore していた設定を、秘密だけ伏せて全部 Git に載せる
- 元ページ: `concepts/current-state-for-new-claude-code-session-1112.md`(「設定の git 追跡」)
- 記録の範囲: キー名と値パターンの二重マスク、検証(キーパス差0、実値0件)、誤検知の例。**本人の逐語**「絶対2がいい」。
- 帰属: **B**
- 足りないもの: スクリプト本体、自動化(未実施)。
- 優先度: **中** — 短くまとまる。公開前にパターンの抜けの確認が必要。

### 22. AI 向けの Vault を「ルール」と「データ」に分けて作り直した
- 元ページ: `concepts/restructure-migration-2026-11.md`、`sources/pre-migration-inventory.md`、`sources/restructure-design-v1.md`〜`v3.md`
- 記録の範囲: 棚卸し(178件)、設計3版、決定 D1〜D13、R/T/S/D の承認区分、コミット表、191ファイル変更・812行追加・3868行削除。
- 帰属: **B**(決定は本人、設計文は AI)
- 足りないもの: 移行後の使い心地、本人の発言の逐語、移行検証の数値(記録なし)。個人情報とリポジトリ名の伏せ字化。
- 優先度: **高** — 資料が最も厚く、判断の履歴が追える。

### 23. AI の常設ルールに溜まった記録を仕分けた
- 元ページ: `concepts/muse-rules-maintenance-202612.md`、`concepts/muse-rules-open-questions-202612.md`、`concepts/muse-space-ui-decisions-202612.md`
- 記録の範囲: 「記録は常設ファイルに書かない」という本人決定、15問の選択肢と回答、作成とレビューの循環の設計。**本人の逐語あり**(「Wiki への書き方はなんでもいい。…」「会社名は残っていい」)。
- 帰属: **B**
- 足りないもの: 整理の前後の分量と効果、循環の実装(未実装)。回答のない A 群7問。会社名や内部パスは公開前に除く判断が必要。
- 優先度: **中** — 題材は新しいが、効果が未確認。

### 24. 喋るキャラ動画: 3D とリップシンクを試して、方向が定まるまで
- 元ページ: `concepts/talking-video-method-history-202612.md`、`concepts/talking-video-lipsync-survey-202612.md`、`concepts/talking-video-character-design-202612.md`、`concepts/talking-video-voice-ai-survey-202612.md`、`concepts/image-to-3d-verification-202612.md`
- 記録の範囲: 方式の変遷、ポリゴン約15万→5,256、3道具の試作結果(MuseTalk のみ成功)、商用利用の調査結論、TripoSG と Object Capture の実機検証。**本人の逐語あり**(「羊は？」「やっぱ違うなー」「こっちの方がイメージにちかい」「テクスチャーもっとポリゴンでいい」)。
- 帰属: **B**
- 足りないもの: 方式は未確定。手順とパラメータ、音質と速度(未測定)、画像、ライセンスの確認。参考作品の扱い。ページ自体が「分類は未確定」。
- 優先度: **低** — 結末が出てから書くほうがよい。

### 25. ローカルで画像を作って「好み」を言語化する(Frutiger 系の4軸)
- 元ページ: `concepts/frutiger-artwork-axes-and-preference-1127.md`
- 記録の範囲: 4軸の定義、本人の評価、使用モデル、seed、サイズ。**本人の逐語あり**(「好みど真ん中」「Ollamaの画像もめっちゃいい。…」)。
- 帰属: **A**(軸の定義と生成の実施者は記録なし)
- 足りないもの: プロンプト本文、画像、技術的な考察。
- 優先度: **低** — 技術の証明としては薄い。

### 26. 32GB の Mac で動く音楽生成モデルと Stable Audio 3 のプロンプト
- 元ページ: `concepts/local-music-generation-models-survey-1126.md`、`concepts/stable-audio-3-prompt-tags-1128.md`
- 記録の範囲: 5モデルの比較、ライセンス、パラメータ表、ジャンル別の実例、出典一覧。
- 帰属: **C**(文献調査の報告。本人の生成結果は記録なし)
- 足りないもの: 自分で生成した結果と音の評価。プロンプト例は他者の引用が多く、そのままの転載は避ける。
- 優先度: **低** — 実機の検証がない。

### 27. 夜間にローカルモデルを cron で働かせる設計
- 元ページ: `concepts/nightly-local-model-cron-policy.md`、`concepts/nightly-okf-record-job-0700-writer-only.md`、`concepts/dreaming-weekly-lightweight-trial.md`
- 記録の範囲: 時刻表、ジョブ3本、事後検査、手動検証の所要時間、ファン音による時刻の制約、Dreaming の中止基準。
- 帰属: **B**
- 足りないもの: 初回の本番結果(未検証のまま、後に構成を廃止)、Dreaming の判定結果(12/2 ごろの予定。記録なし)。
- 優先度: **低** — 廃止した構成で、結果がない。

### 28. IaC で IAM を最小権限にするときの落とし穴(職場の経験)
- 元ページ: `concepts/career-material-1-role-scope.md`〜`career-material-6-timeline.md`(主に 3、4)
- 記録の範囲: 症状→切り分け→決め手→再発防止の形で複数件。数値と固有名は意図的に除かれている。
- 帰属: **C**(ページに「本人未確認」「多くはAIチーム名義で、本人個人の役割は断定できない」とある。**本人が関与を確認できれば B に上がる可能性**)
- 足りないもの: 本人の関与の確認、**勤務先の公開可否**、再現コード。
- 優先度: **低**(確認が取れれば高) — 技術的な中身は濃いが、現状は本人の経験として出せない。

### 29. 環境をまたぐデプロイ障害と CI の落とし穴(職場の経験)
- 元ページ: ネタ28と同じ
- 記録の範囲: 古いデプロイ参照で削除できないループ、ローカル実行時の state の取り違え、CI 通知スクリプトの判定不具合。
- 帰属: **C**(同上)
- 足りないもの: 同上。切り分けの一部は「原本に記載なし」。
- 優先度: **低**(確認が取れれば中〜高) — 同じ理由。

---

## ネタにしなかったページ

| ページ(`concepts/`) | 理由 |
| --- | --- |
| `m2-macbook-inference-optimization`、`m2-macbook-qwen3-coder-31b-limits` | 速度の数値はあるが、測定条件と実施の記録がない。次の一歩が「把握する」「検証する」で、実測かは不明 |
| `mac-mini-2012-vs-raspberry-pi-5-inference` | 同上。測定手順がない |
| `local-model-swap-trial` | モデル名も数値もない |
| `okf-template-sample` | テンプレートの見本 |
| `paid-note-plan-progress` | note の企画で技術記事ではない。非公開向けの内容を含む |
| `career-material-*` | ネタ28・29にまとめた |
| `taskboard-status-1112` | 状態の控えのみ。つまずきや判断の記録がない |
| `openclaw-docker-project-evaluation` | 評価と提案が中心で、判断は未決 |
| `review-and-hermes-agent-migration-open` | 未決。移行先は未調査 |
| `openclaw-gists-and-google-oauth-production` | 短い控え。URL と認可情報の扱いに注意 |
| `conversation-memory-sqlite-retired-okf-md-canonical`、`private-mechanism-removed-secret-masking-only`、`record-research-design-results-after-completion` | 本人の方針の短い記録。単独では分量不足(ネタ22の補足向き) |
| `host-openclaw-and-data-bind-mount-caution`、`resident-processes-cleanup-old-gateway-stopped`、`open-issues-as-of-1106`、`current-state-and-open-items-1121` | 注意書き・整理・未決の控え |

`entities/` 2ページは束ね先の説明のみ。`sources/okf-migration-record` は移行の記録で、ネタ22の補足向き。

---

## まとめ

### 総数と内訳

**29本**(重複する題材はまとめた数え方。分け方で増減する)

| 帰属 | 本数 | ネタ番号 |
| --- | --- | --- |
| A | 2 | 12、25 |
| B | 22 | 1〜11、15〜24、27 |
| C | 5 | 13、14、26、28、29 |

| 優先度 | 本数 | ネタ番号 |
| --- | --- | --- |
| 高 | 8 | 1、2、3、5、9、10、16、22 |
| 中 | 14 | 4、6、7、8、11、12、13、15、17、18、19、20、21、23 |
| 低 | 7 | 14、24、25、26、27、28、29 |

### 最初に書くのに向く上位3つ

1. **ネタ1(予定登録と直通コマンド)** — 失敗例、測定値、指示文では直らないという判断、構造的な解決まで一本の筋がある。「技術の証明」に最も向く。書く前に、本人が担った部分を確認する。
2. **ネタ9(launchd と TCC)** — 事実が具体的で、AI 環境の予備知識がなくても読める。本人の感想への依存が小さい。複数ページから時系列を組む作業は必要。
3. **ネタ2(埋め込みモデルの追い出し)** — 症状、実測、対処、復帰がそろう。食い違う測定は「未解明」と書く。ネタ3と合わせて1本にもできる。

次点はネタ16(小さく完結し、すぐ書ける)とネタ22(資料は厚いが、伏せ字化の手間が大きい)。

### 全体の注意

- **本人の逐語は少ない。** 技術ネタでは短い判断の言葉が中心で、感想や動機はほぼ要約か記録なし。どのネタも、書く前に本人への聞き取りが要る。
- **A が2本だけ**なので、一人称で出すなら「判断は自分、実装と調査は AI との共同」という書き分けが基本になる。
- **公開前の確認:** 氏名の表記がページにより異なる。会社名、Gist の URL、ローカルのパス、ユーザー名、勤務先由来の記録、個人の予定やメールに関わる記述は伏せる判断が必要。
- **情報の鮮度:** 11月の構成の多く(n8n、夜間ジョブ、6役構成)はすでに廃止・変更されている。記事には時点と版を明記する。
