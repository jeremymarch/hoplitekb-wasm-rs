To build and test with files in www directory:  

if not installed:  
cargo install -f wasm-bindgen-cli

1. cargo build --target wasm32-unknown-unknown --release (--no-default-features)

2. wasm-bindgen --target web --no-typescript --remove-name-section --remove-producers-section --out-dir www/ target/wasm32-unknown-unknown/release/hoplitekb_wasm_rs.wasm

3. python3 -m http.server --directory www 8000

4. http://0.0.0.0:8000/

The page in www needs the default features.

## Smaller builds

`toggle` and `translit` are always included. The other functions are optional features, all on by default:

| Feature | Function |
|---|---|
| `hgk_convert` | `convert` |
| `hgk_strip` | `strip_diacritics` |
| `hgk_compare` | `compare` |
| `hgk_compare_multiple_forms` | `compare_multiple_forms` |
| `check_accent` | `check_accent` (also adds the hc-nouns crate) |

Use `--no-default-features` in step 1 to leave them all out, and `--features` to add back the ones you need:

    cargo build --target wasm32-unknown-unknown --release --no-default-features --features "hgk_compare_multiple_forms"

In step 2, `--remove-name-section` and `--remove-producers-section` remove debugging names which the browser does not need.

Optionally, wasm-opt (`brew install binaryen`) makes the file a little smaller. Run it after step 2:

    wasm-opt -Oz --enable-bulk-memory --enable-reference-types --enable-multivalue --enable-mutable-globals --enable-sign-ext --enable-nontrapping-float-to-int www/hoplitekb_wasm_rs_bg.wasm -o www/hoplitekb_wasm_rs_bg.wasm
  

https://rustwasm.github.io/docs/book/introduction.html
