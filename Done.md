# [Home](Home) - [Todo](Todo) - Done - [Not Doing](NotDoing) 

---
* [x] combine derive: `#[derive(Copy, Clone)]`

* [x] adjust use of slice arrays

```
const BROWSERS: &[&str] = &["firefox", "chrome"];
```

---
* [x] add test whitespace only - > "" 

* [x] add --no-confirm to publish.sh

* [x] split lib.rs

ref: https://github.com/rust-lang/regex/tree/master/src

---

* [x] auto the release

https://crates.io/crates/cargo-release/0.11.2

* [x] add change log 
---

* [x] ~~with benchmark~~ try simplify text processing code: use regexes more for detecting title case

* [x] is current matching case behaviour actually covered by test? (check use of lower case) 

---
add negative tests:

* [x] 0 length string

docs:

* [x] add `use x` in example. 

add missing features:

* [x] add is_an(word) -> bool

* [x] add numbers (read_numbers_literally) 

* [x] add other

* [x] handle spaces (take first word), hyphenation

* [x] test more cases:

```
console.log(a('2')); // 'a 2'
console.log(a('8')); // 'an 8'
console.log(a('1892')); // 'a 1892' -> read "a one thousand eight hundred ninety-two"
console.log(a('1892', { numbers: 'colloquial' })); // 'an 1892' -> read "an eighteen ninety-two"
```

* [x] add docs (auto with rust?)

* [x] pub as crate -> cargo.io

* [x] add test harness to test cargo.io
______
* [x] br: handle mixed case. If all upper, assume acronym. Ugly -> An (not an)

* [x] refactor (see TODO in code)

* [x] review the original tests at https://github.com/tandrewnichols/indefinite/blob/master/test/indefinite.js
______
