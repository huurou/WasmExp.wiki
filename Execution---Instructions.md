# Instructions 命令

## Numerix Instructions 数値命令

### t.const c (c:定数)

```
push(c);
```

### t.unop 単項演算子

```
c1 := pop();
c := unop(c1);
push(c);
```

### t.binop (二項演算子)

```
c2 := pop();
c1 := pop();
c := binop(c1,c2);
push(c);
```

## Variable Instructions 変数命令

### local.get x (x:ローカルインデックス)

```
F := currentframe;
val := F.locals[x];
push(val);
```

### local.set x (x:ローカルインデックス)

```
F := currentframe;
val := pop();
F.locals[x] <- val;
```

### local.tee x (x:ローカルインデックス)

```
val := pop();
push(val);
push(val);
local.set x;
```

## Control Instructions 制御命令

### call x (x:関数インデックス)

````
F := currentframe
a := F.module.funcaddrs[x]; // 関数アドレス取得
invoke(a);
````

### call_indirect x y (x:テーブルインデックス y:タイプインデックス)

```
ta := F.module.tableaddrs[x]; // テーブルアドレス取得
tab := S.tables[ta]; // テーブルインスタンス取得
ft_expect := F.module.types[y]; // 想定される関数タイプ取得
i := pop(); // エレメントインデックス取得(i32)
r := tab.elem[i]; // 関数参照取得
ref a := r; // 関数アドレス取得
f := S.funcs[a]; // 関数インスタンス取得
ft_actual := f.type; // 実際の関数タイプ取得
! ft_actual == ft_expect;
invoke(a);
```

## Bolcks ブロック

### Entering instr* with label L ラベルLを伴っての入場

```
push(L);
// 命令シーケンスinstr*の最初にジャンプ
```

### Exiting instr* with label L ラベルLを伴っての退場

```
val^* := popvalues(); // 値以外が出るまで全部ポップ
pop(); // !スタックトップがLであること
push(val^*); // val^*をスタックに戻す
// Lに関連付けられた構造制御命令のendの後ろまでジャンプ？？？
```

## Function Calls 関数呼び出し

### invoke(a) 関数アドレスaの呼び出し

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

### Returning from a function 関数からのreturn

returnやtrapによる中止を行わずに関数の末尾に到達した場合

```
F := currentframe;
n := F.arity; // 戻り値アリティ
val^n := pop(n);
pop(); // !スタックトップがFであること
push(val^n); // 戻り値をスタックに戻す
// 元の呼び出しの後ろの命令にジャンプ
```
