# Execution 実行

## Instructions 命令

### Control Instructions 制御命令

#### call x (x:funcidx)

````
F := currentframe
a := F.module.funcaddrs[x]; // 関数アドレス取得
invoke(a);
````

### Bolcks ブロック

#### Entering instr* with label L ラベルLを伴っての入場

```
push(L);
// 命令シーケンスinstr*の最初にジャンプ
```

#### Exiting instr* with label L ラベルLを伴っての退場

```
val^* := popvalues(); // 値以外が出るまで全部ポップ
pop(); // !スタックトップがLであること
push(val^*); // val^*をスタックに戻す
// Lに関連付けられた構造制御命令のendの後ろまでジャンプ？？？
```

### Function Calls 関数呼び出し

#### Invocation function address a 関数アドレスaの呼び出し

```
f := S.funcs[a]; // 関数インスタンス
[t1]^n -> [t2]^m := f.type; // n:引数アリティ n:戻り値アリティ
t^k := f.code.locals; // k:ローカル変数の数
instr* end := f.code.body
val^n := pop(n);
F := frame { // フレーム作成
  arity: m,
  module: f.module,
  locals: val^n + default(t)^k
};
push(F);
L := lable { // ラベル作成
  arity: m,
  instrs: []
};
enter(L, instr* end);
```

#### Returning from a function 関数からのreturn

```
F := currentframe;
n := F.arity; // 戻り値アリティ
val^n := pop(n);
pop(); // !スタックトップがFであること
push(val^n); // 戻り値をスタックに戻す
// 元の呼び出しの後ろの命令にジャンプ
```

## Modules モジュール

### invocation 呼び出し

エクスポートされている関数をインスタンスから呼び出す

#### invoke(S, funcaddr, val^n) 引数をval^nに入れて呼び出す`
```
funcinst := S.funcs[funcaddr]; // 関数インスタンス
[t1^n] -> [t2^m] := funcinst.type;
F := { module: {}, locals ε}; // ダミーフレーム
push(F);
push(val^n);
invoke(funcaddr);
// returnされたら
pop(val^m);
```










