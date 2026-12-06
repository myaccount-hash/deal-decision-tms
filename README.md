# deal

作業の前に，エージェントが立場を持って示すカードで決めごとをユーザとそろえ，そろえた決めごとに従って作業する．

**エージェントは前提の変化に弱い．** 対話の途中で前提が変わっても，その前提に頼っていた決めごとを見直さないまま作業を続けるので，古い前提で決めたことと新しい前提で決めたことが食い違った成果物ができる．

そこでdealは，決めごとを，Truth Maintenance System(TMS)の依存関係と，Y-statementで書く決定ログの記録を合わせた形で持つ．どの決めごとが何に頼っているかと，なぜその案を選んだかを両方残すので，前提が変わっても影響する決めごとだけを理由とともに見直せ，決めごとどうしが整合した設計を保てる．

> **English summary:** deal is a Claude Code skill for aligning design decisions with an AI agent before it does the work. AI agents are weak at handling changed premises: when a premise changes mid-conversation, they keep working without revisiting the decisions that relied on it, and the output ends up mixing decisions made under old and new premises. deal addresses this by combining a truth maintenance system (TMS) with an architecture decision log written as Y-statements. Each decision records the chosen option, rejected alternatives, rationale, and trade-off, plus explicit dependencies on facts and requirements. When a premise changes, only the decisions that depend on it are reopened. Decisions change only through their dependencies, never by plain user pressure, and every change needs the user's approval. The result is a set of design decisions that stays consistent.

## インストール（Claude Code）

```
/plugin marketplace add myaccount-hash/myaccount-hash-skills
/plugin install deal@myaccount-hash-skills
```

## インストール（claude.ai）

リポジトリのルートで`(cd skills && zip -r ../stance-set.skill stance-set)`を実行して`stance-set.skill`を作り，Customize > Skillsからアップロードする．

## 使い方

大文字で書いたときだけ動く．

| 語 | 動き |
| --- | --- |
| `DEAL` | 新しいステートメントセットを始める．添えた文を目的として読む． |
| `RESUME` | 渡したステートメントセット(`.st.md`)の続きから再開する． |
| `CHORE` | すべてのカードを1回で示す簡易な進め方で始める．ステートメントセットを渡せば続きから再開する． |
| `OK` | カードを承認する．IDを添えればそのカードだけ，添えなければそのラウンドで示された承認の要るカードすべて． |
| `DUMP` | ステートメントセットを`.st.md`に書き出す． |
| `RUN` | 承認したカードに従って作業する． |

エージェントは1回に10枚までカードを示す(`CHORE`では上限なし)．その場で使える語は，毎回の返答の末尾の状態に示される．承認しないカードには，コメントや異論を書き足して返せばよい．

```
OK R1 D2
D3 〜のほうがよいのでは
```

## 仕組み

### 2つの仕組みの弱点

決定ログ(ADRなど)は，選んだ案と退けた案，理由と代償を残す．しかし，ある前提が変わったときにどの決定を見直せばよいかは記録からわからず，見直しが漏れて決定どうしが食い違っていく．

TMSは，信念ごとにそれを支える根拠への依存を持ち，根拠が取り消されると依存する信念を自動で取り消す．しかし，根拠が変わったあとに何を選び直すかは扱わず，退けた案や代償も残さない．

### 合わせ方

dealでは，決めごとをカードとして書き，カードどうしの依存をTMSのように持たせる．判断カードの本文は決定ログとして書く．

| TMS | 決定ログ | deal |
| --- | --- | --- |
| 前提(仮定) | 決定の背景 | 前提カード(事実F，要件R) |
| 導かれた信念 | 決定 | 判断カード(D) |
| 根拠(justification) | 決定が頼る事柄 | 判断カードの`dependsOn` |
| IN / OUT | 決定の状態 | `status`(`proposed`，`accepted`，`returned`) |
| 根拠の取り消しの伝播 | 見直し | 差し戻し |
| 矛盾の検出 | なし | 食い違いを判断カードとして起票 |
| なし | 選んだ案，退けた案，理由，代償 | 判断カードの本文の2文 |

判断カードの本文は，Y-statementにならって次の2文で書く．

> 〈選んだ案〉方式を選び，〈退けた案〉方式を退けた．〈理由〉ためで，〈代償〉ことを受け入れる．

### 整合を保つ規則

- **判断は依存先の変更でだけ変わる．** ユーザに言われただけでは選んだ案を変えない．異論に新しい前提の裏付けがあれば，その前提をカードにして`dependsOn`に入れ，判断を導き直す．判断が依存関係から導かれたものに限られ，迎合で変わらない．
- **前提が変わると，直接依存する判断だけを差し戻す．** 差し戻したカードは再び承認されるまで前の本文のまま効力を持つ．同じ本文で再び承認されたら伝播を止めるので，前提の変更で検討済みの判断がまとめて崩れない．
- **決めごとの変更はユーザの承認を通す．** TMSのように自動で書き換えず，カードを`accepted`にするのはユーザの`OK`だけとする．承認済みのカードを消すときも，削除を伴う判断カードを承認して消す．
- **食い違いは毎ラウンド探す．** カードどうしの食い違いと，規則が決めていない場面を見つけたら，判断カードとして起票する．
- **記録をたどれるように残す．** 事実，要件，判断の欠番は再利用しない．作業環境の事柄は前提カードにして，ステートメントセットを読み込むたびに今の環境と照らす．

## ステートメントセットの例

[st-deal.st.md](st-deal.st.md)は，このスキル自体の設計をdealで決めたステートメントセットである．

参考として，このステートメントセットのカードどうしの依存(`dependsOn`)を図にした．

![st-deal.st.mdのカードの依存関係](docs/images/stance-set-dependencies.drawio.svg)
