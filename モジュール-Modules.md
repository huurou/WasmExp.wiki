# モジュール Modules

- types functype[]
- funcs func[]
- tables table[]
- mems mem[]
- globals global[]
- elems elem[]
- datas data[]
- start start?
- imports import[]
- export export[]

いずれのvecも空の可能性がある

## インデックス Index

- typeidx
- funcidx
- tableidx
- memidx
- globalidx
- elemidx
- dataidx
- localidx
- labelidx

いずれもu32

## タイプ Type

関数型を定義

## 関数 Function

{type typeidx, locals valtype[], body expr}

終了時に関数の結果型に一致するスタックを生成する必要がある

## テーブル Table

{type tabletype}

参照型の集合

## メモリー Memory

{type memtype}

## グローバル Global

{type globaltype, init expr}

## エレメントセグメント Element Segment

- elem: {type reftype, init expr[], model elemmode}
- elemmode: passive, active {tabletableidx, offset expr}, declarative

## データセグメント Data Segment

- data: {init byte[], mode datamode}
- datamode: passiv, active{memory memidx, offset expr}

## 開始関数 Start

func funcidx

## エクスポート Export

- export: {name name, desc exportdesc}
- exportdesc: func funcidx | tabletableidx | mem memidx | global globalidx

## インポート Import

- import: {module name, name name, desc importdesc}
- importdesc: func funcidx | tabletableidx | mem memidx | global globalidx
