Rust 1.49 was added, but the following kata are not compatible. Please help updating them.

This is most likely because `rand` changed `gen_range(a, b)` to `gen_range(a..b)`.