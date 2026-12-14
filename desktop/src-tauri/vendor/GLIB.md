# GLib 0.18.5 backport

The GTK 3 dependencies of Tauri 2 require GLib 0.18. The first release
with the fix for [RUSTSEC-2024-0429](https://rustsec.org/advisories/RUSTSEC-2024-0429.html)
is 0.20.0. Remove the Cargo patch and this directory when the GTK stack
can use a fixed release.

The source is the [glib 0.18.5 crate](https://static.crates.io/crates/glib/glib-0.18.5.crate)
with SHA-256 `233daaf6e83ae6a12a52055f568f9d7cf4671dabb78ff9560ab6da230ce00ee5`.
We backported [gtk-rs-core commit b5a4071](https://github.com/gtk-rs/gtk-rs-core/commit/b5a4071e439bef2b5eea76c3aa25e5ae84839e34)
in `src/variant_iter.rs`. The output pointer passed to `g_variant_get_child`
must be mutable. The original MIT license and copyright are included.

The local dependency on [glib-macros 0.18.5](https://static.crates.io/crates/glib-macros/glib-macros-0.18.5.crate)
uses the archive with SHA-256 `0bb0228f477c0900c880fd78c8759b95c7636dbd7842707f49e132378aa2acdc`.
Both crates retain their MIT licenses. The additional local changes are

- Check pointers in object and value conversions and the generated boxed
  conversions in `boxed_derive.rs`, including in release builds. Callers
  still have to uphold the FFI ownership and lifetime contracts.
- Truncate pointer slices using `pop` to restore the terminator before drop.
- Omit the input value from the unknown log level panic.
- Validate the string vector terminator through the C representation in
  the conversion test. The terminator is outside the Rust slice.

To exercise the changes on Linux with GLib development files installed,
copy both directories side by side and run this in the `glib-0.18.5` copy.

```sh
cargo test --release --lib
```
