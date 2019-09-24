# [Home](Home) - Todo - [Done](Done) - [Not Doing](NotDoing) 

* [x] add test whitespace only - > "" 

* [x] add --no-confirm to publish.sh

* [ ] split lib.rs

ref: https://github.com/rust-lang/regex/tree/master/src

* [ ] PR for cargo-release to exit non 0 if user confirm N

* [ ] pub cli - to github pages? (does not make sense on crates as is not a Rust utility..)

- ideally use Travis or AppVeyor to build to Mac, Windows, Linux

ref: https://rust-lang-nursery.github.io/cli-wg/tutorial/packaging.html

* [x] auto the release

https://crates.io/crates/cargo-release/0.11.2

* [x] add change log 

* [ ] setup build badge

appveyor - used for 'rand' crate:

https://www.appveyor.com/

travis - familiar. used by 'regex' crate: (which also uses appveyor!)

https://travis-ci.org/rust-lang/regex

* [ ] copy nice badges from regex: (all but the 2nd one)

```
[![Build status](https://travis-ci.com/rust-lang/regex.svg?branch=master)](https://travis-ci.com/rust-lang/regex)
[![Build status](https://ci.appveyor.com/api/projects/status/github/rust-lang/regex?svg=true)](https://ci.appveyor.com/project/rust-lang-libs/regex)
[![Coverage Status](https://coveralls.io/repos/github/rust-lang/regex/badge.svg?branch=master)](https://coveralls.io/github/rust-lang/regex?branch=master)
[![](https://meritbadge.herokuapp.com/regex)](https://crates.io/crates/regex)
[![Rust](https://img.shields.io/badge/rust-1.28.0%2B-blue.svg?maxAge=3600)](https://github.com/rust-lang/regex)
```

https://crates.io/crates/regex

https://docs.travis-ci.com/user/languages/rust/

https://doc.rust-lang.org/cargo/guide/continuous-integration.html

* [ ] benchmark test (itest?) 

* [x] ~~with benchmark~~ try simplify text processing code: use regexes more for detecting title case

* [ ] add more irregular words. 'eu-' = http://www.thefreedictionary.com/words-that-start-with-eu says there are over 1800 words starting with "eu" alone.

* [ ] ? allow extension text files, to add more irregular words?

* [x] is current matching case behaviour actually covered by test? (check use of lower case) 

* [ ] add enum option for casing: lower, allCaps, Title, matching. Default to matching (current behaviour) 

* [ ] add non-USA support ('a herb'). Check word list spellings. 

* [ ] up docs if needed (any new options)
