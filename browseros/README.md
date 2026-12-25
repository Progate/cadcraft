# BrowserOS のための変更（Progate/cadcraft の browseros）

storytold/cadcraft の上に、BrowserOS の Rust の target（`wasm32-browseros-linux-musl`）で組むための変更を足したブランチ。
使う側は Progate/packages の `packages/browser-cad/native/Cargo.toml` で、このブランチのコミットを rev で指す。

## 変更

### `cfg(target_arch = "wasm32")` はブラウザーの wasm を指す

上流は wasm32 をすべてブラウザーとして扱い、wasm-bindgen・web-sys の経路を選ぶ。BrowserOS は wasm32 だが、スレッド・
ファイル・時計が Linux の syscall で動くので、Linux と同じネイティブの経路を通す。`.rs` と `Cargo.toml` の
`target_arch = "wasm32"` を `all(target_arch = "wasm32", target_os = "unknown")` に変える。変換は手で直さず
`browseros/narrow-wasm-cfg.py` でかける（Progate/craft-libs の browseros-* と同じスクリプト）。
`crates/fonts/build.rs` の `CARGO_CFG_TARGET_ARCH` の判定も、同じくブラウザーの wasm だけに絞る。

### craft-libs と egui は Progate の fork

craft-libs は Progate/craft-libs の `browseros-cadcraft`、egui は Progate/egui の `browseros-cadcraft` のコミットへ向ける。

### 作業スペースの保存を使えるようにする

パネルの並びなどを保存する `apps/cadcraft/src/workspace.rs` はデスクトップ版の実行ファイルの中にある。BrowserOS の窓は
別の実行ファイル（packages の native/）が持つので、`cadcraft-ui-egui` の `workspace` として同じファイルを出す。

### 更新の確かめを持たない

BrowserOS にはパッケージとして配るので、ブラウザー版と同じく Help の「Check for Updates…」を外す。

## 上流に合わせて上げるとき

storytold の新しいコミットをこのブランチに merge し（rebase しない）、コンフリクトは上流の側を取ってから
`python3 browseros/narrow-wasm-cfg.py` をかけ直して commit する。craft-libs・egui の rev が変わったら、Progate の
`browseros-cadcraft` も同じ手順で上げてから Cargo.toml の rev を揃える。
