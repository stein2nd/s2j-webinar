# S2J Webinar - 起草用

確定した仕様の正本は [`../docs/`](../docs/) です。索引は [`../docs/specs.md`](../docs/specs.md) です。

このディレクトリは、**仕様の改訂案** と、**進行中イニシアチブの証跡三点** の起草に使います。

## 仕様ドラフト `{@docs_mod_readme:s-h001}`

1. 改訂案をここに置く (必要なら `docs/` と同じレイヤー構成で)
2. レビューし、合意する
3. 合意内容を `docs/` に反映する
4. 起草ファイルは反映後に片付けてよい (ディレクトリ自体は残す)

## イニシアチブ証跡 (作業中) `{@docs_mod_readme:s-h002}`

進行中の実装・改修では、下記の三点をここに置きます。

* `modification.md`
* `status.md`
* `test-results.md`

完了条件を満たしたら `docs/archive/impl-<slug>/` または `docs/archive/mod-<slug>/` にフリーズし、このディレクトリの三点は削除してかまいません。

詳細は [../docs/governance/documentation_governance.md](../docs/governance/documentation_governance.md) と [../docs/archive/README.md](../docs/archive/README.md) です。

空のままでもかまいません。

## 進行中の改訂案 `{@docs_mod_readme:s-h003}`

(なし — v0.0.2運用素材は [`../docs/operational_material_index.md`](../docs/operational_material_index.md) に反映済)

実装仕様 **v0.0.1** の正本は [`../docs/`](../docs/) で fix です。
