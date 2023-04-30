# 命令 Instructions

## 数値命令 Numeric Instruction

### 定数 Constant

### 単行演算 Unuary Operation (unop)

#### 整数単項演算 (iunop)

- clz: 最上位ビットから連続した0の数 count leading zeros
- ctz: 最下位ビットから連続した0の数 count trailing zeros
- popcnt: 立っているビットの数

#### 小数単項演算 (funop)

- abs
- neg
- sqrt
- ceil
- floor
- trunc
- nearest

### 二項演算 Binary Operation (binop)

#### 整数二項演算 (ibinop)

- add
- sub
- mul
- div_sx
- rem_sx
- and
- or
- xor
- shl
- shr_sx
- rotl
- rotr

#### 小数二項演算 (fbinop)

- add
- sub
- mul
- div
- min
- max
- copysign

### テスト Test (testop)

#### 整数テスト (itestop)

- eqz

### 比較 Comparison (relop)

#### 整数比較 (irelop)

- eq
- ne
- lt_sx
- gt_sx
- le_sx
- ge_sx

#### 小数比較 (frelop)

- eq
- ne
- gt
- le
- ge

### 変換 Conversion (cvtop)

- wrap
- extend
- trunc
- trunc_sat
- convert
- demote
- promote
- reinterpret

## ベクトル命令 Vector Instruction

いっぱいある…

## 参照命令 Refernce Instruction

- ref.null reftype: 参照型のnull値
- ref.is_null: null判定
- ref.func funcidx: 関数インデックスの関数参照生成

## パラメトリック命令 Parametric Instruction

- drop
- select (valtype*): 3 番目のオペランドがゼロかどうかに基づいて、最初の 2 つのオペランドのいずれかを選択する

## 変数命令 Variable Instruction

- local.get localidx
- local.set localidx
- local.tee localidx
- global.get globalidx
- global.set globalidx

## テーブル命令 Table Instruction

- table.get tableidx: 要素をテーブルにロードする
- table.set tableidx: 要素をテーブルに格納する
- table.size tableidx: テーブルのサイズを返す
- table.grow tableidx: 指定した数値でテーブルを大きくし、以前のサイズを返す
- table.fill tableidx: 範囲内の全てのエントリを特定の値に設定する
- table.copy tableidx tableidx: テーブルをコピーする dst src
- table.init tableidx elemidx: 要素をテーブルにコピーする
- elem.drop elemidx: 要素セグメントを削除する

## メモリ命令 Memory Instruction

いっぱいある…

## コントロール命令 Control Instruction

blocktype: typeidx, valtype?
- nop: なにもしない
- unreachable: 例外
- block blocktype instr* end
- loop blocktype instr* end
- if blocktype instr* else instr* end
- br labelidx*
- br_if labelidx*
- br_table vec(labelidx) labelidx
- return
- call funcidx
- call_indirect tableidx typeidx

## 式 Expression

instr* end
