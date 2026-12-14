# GLib 0.18.5 backport

The GTK 3 dependencies of Tauri 2 require GLib 0.18. The first release
with the fix for [RUSTSEC-2024-0429](https://rustsec.org/advisories/RUSTSEC-2024-0429.html)
is 0.20.0. Remove the Cargo patch and this directory when the GTK stack
can use a fixed release.

The source is the [glib 0.18.5 crate](https://static.crates.io/crates/glib/glib-0.18.5.crate)
with SHA-256 `233daaf6e83ae6a12a52055f568f9d7cf4671dabb78ff9560ab6da230ce00ee5`.
The only change is [gtk-rs-core commit b5a4071](https://github.com/gtk-rs/gtk-rs-core/commit/b5a4071e439bef2b5eea76c3aa25e5ae84839e34)
in `src/variant_iter.rs`. The output pointer passed to `g_variant_get_child`
must be mutable. The original MIT license and copyright are included.

To exercise the affected iterator on Linux with GLib development files
installed, run the following in a temporary copy of `glib-0.18.5`.

```sh
cargo test --release --lib test_variant_str_iter
```
