# Branch `wren-core-0.9.0-quote-column-names`

A pinned patch of wren-semantic-core 0.9.0 (crates.io) used by Xyren until the fix is released upstream.

- Base: `2870c2244fa6a2b1a9407e389f35068692b35f9d`, "chore(main): release wren-rust-core 0.9.0 (#2912)": the
  commit the crates.io 0.9.0 package names in `.cargo_vcs_info.json`. The `src/`, `Cargo.toml` and `LICENSE` of
  `core/wren-core/core`, `core/wren-core-base` and `core/wren-core-base/manifest-macro` at this commit are identical
  to the published `wren-semantic-core`, `wren-core-base` and `wren-manifest-macro` 0.9.0 crates.
- Change: one commit. It quotes the column name in four `create_wren_expr_for_model` calls of
  `core/wren-core/core/src/logical_plan/analyze/plan.rs`, and adds the regression test
  `core/wren-core/core/tests/quoted_column_names.rs`. Nothing else in the crates differs.
- License: Apache-2.0, as upstream (`core/wren-core/core/LICENSE`).
- Remove this patch (the `[patch.crates-io]` entry) when upstream releases the fix.
