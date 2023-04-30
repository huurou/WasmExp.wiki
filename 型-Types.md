# 型 Types

## 数値型 NumberType

i32, i64, f32 ,f64

それぞれint, long, float, double

符号の有無は文脈で解釈される

## ベクトル型 VectorType

128Vector

## 参照型 ReferenceType

funcref, externref

funcref: 関数全てへの参照

externref: 外部から渡される参照

## 値型 ValueType

数値型, ベクトル型, 参照型

## 結果型 ResultType

関数や命令の実行結果 数値型のコレクション

## 関数型 FunctionType

関数のシグネチャ 結果型→結果型

## リミット Limit

サイズの範囲を示す

メモリー型とテーブル型に用いられる

min: u32, max?;u32

## メモリ型 MemoryType

リミットでサイズ範囲を指定する。単位はページ

## テーブル型 TableType

リミット 参照型

## グローバル型 GlobalType

グローバル変数

可変/不変な値型

## 外部型 ExternalType

関数型, テーブル型, メモリ型, グローバル型