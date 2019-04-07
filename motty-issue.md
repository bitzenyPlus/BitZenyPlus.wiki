## motty氏が主張した弱点を整理

### 問題の発生地点
`hashdb`はZNYの初期起動時間を短縮させるために特別に考案された装置です。 これが必要な理由は、ZNYは公正な配分のためにBTCの`sha256d`の代わりに`yeScrypt0.5`を使用します。 ただし,これがBTCよりスピードが遅いです。 そのため,その遅い問題を解決するためにhashdbを使っています。 一般的な場合,問題が全く発生しません。

### mottyさんの主張 - `正確な確認が必要 事実と異なることもある。`
hashdbは`100`個のブロックを保存します。 ただ、この部分でDBが100個の孤児ブロック(orphan)でいっぱいになる場合bitzenydが異常に終了されます。 これはpoolにDDOS攻撃をするとシャットダウンされます。 そして最悪の場合にpoolサーバーのディスク空間がぎっしり詰まればwallet.datが復旧不可能な損傷を受けることができます。

### しかし,この攻撃が不可能な理由。
`100`個の孤児ブロック(orphan)を作るためには、1つのpoolサーバに約一週間(`6.25日`)が所要されます (90*100/60/24)。 ZNYは`DarkGravityWave`を使ってこれがブロック生成を保護します。 このDDOS攻撃が成功するにはとても大きい費用がかかります。 そして攻撃者が得る利益は全然ありません。 そのため、その事態が発生する確率はほとんど `0%` です。

### これからの取り組み(開発者)
hashdbが深刻な問題ではないと思います。 しかし,motty氏が弱点を主張し,そのうちの一部分は私も同意する次第です。 そこで,`hashdb`を削除するか存続するか(あるいは問題になる一部分だけ除去)決定する討論が必要です。

### 結論
一般ユーザーは心配する必要がありません。 ただし,pool運営者は(非常に低い確率ですが)DDOS発生時,マニュアル通りに実行してください。追加でhashdbが導入されてから`2年以上`何の問題がなかったので、突然大きな問題にはなりません。 安心してもいいです。公式のアップデートを待ってください。

-----

### マニュアル
#### bitzeny mining pool 運営者にDDOSの対処要領,

##### 必須事項:
 - `wallet.dat`をバックアップする。 DDOS攻撃を受けると,深刻な場合,walletが破損しかねない。

##### 対処要領:
 - 1. bitzenydをrestartする。
 - 2. restartされない場合、reindexあるいはreindex-chainstateを実施。
 - 3. reindexされない場合、ブロックチェーン全体を再ダウンロード。(3日以上所要)あるいは`bootstrap`
https://github.com/BitZenyChains/BootStrap/blob/master/releases.ja.md
 - 4. bitzenydをrestartする。

-----

### この影響の他のコイン一覧

#### 影響を受ける:
 - Jagaricoin https://github.com/jagaricoin-project/jagaricoinR/blob/master/src/hashdb.cpp
 - WAVI https://github.com/wavidev-the-man/wavi/blob/master/src/hashdb.cpp
 - Bellcoin https://github.com/bellcoin-org/bellcoin/blob/master/src/hashdb.cpp
#### 未確認:
 - YTN(old v2.0.x) https://github.com/conan-equal-newone/yenten/blob/master/src/hashdb.cpp