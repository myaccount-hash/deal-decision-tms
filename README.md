# deal

ユーザが決め，エージェントは立場を持って作る．

## インストール（Claude Code）

```
/plugin marketplace add myaccount-hash/myaccount-hash-skills
/plugin install deal@myaccount-hash-skills
```

## インストール（claude.ai）

リポジトリのルートで`scripts/build-skill.sh deal`を実行して`dist/deal.skill`を作り，Customize > Skillsからアップロードする．

## 返答の語

カード番号を添えて返す．

- `OK`: カードの推奨と理由で確定する．番号がなければ，推奨を持つカードすべてに返したことになる．
- それ以外: コメント．カード宛てでも宛てなしでもよく，まとまっていなくてよい．

```
C1 OK
C2 〜のほうがよいのでは
```

## コマンド

それだけで書くとコマンドになる．「記録して」のような文でもよい．

- `DEAL`: ラウンドを始める．
- `SORT`: 渡した候補とデッキから，今決めるカードを選んで出す．
- `FIX`: 指定した`.deal.md`を直すカードを出す．
- `SAVE`: 確定したカードを`.deal.md`に書く．
- `SHOW`: 確定したカードをチャットに出す．
- `RUN`: 確定したカード，または指定した`.deal.md`に従って成果物を作る．作ったあと，エージェントが決めた判断の一覧が出る．
