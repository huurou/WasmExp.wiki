# Execution 実行

## Instructions 命令

## Modules モジュール

### invocation 呼び出し

エクスポートされている関数をインスタンスから呼び出す

#### invoke(S, funcaddr, val^n) 引数をval^nに入れて呼び出す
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










