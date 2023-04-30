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