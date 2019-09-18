# TODO - [Home](Home)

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

* [ ] review the original tests at https://github.com/tandrewnichols/indefinite/blob/master/test/indefinite.js

* [ ] add non-USA support ('a herb')

* [x] add docs (auto with rust?)

* [ ] up docs if needed (any new options)

* [ ] pub as crate -> cargo.io

* [ ] add test harness to test cargo.io
