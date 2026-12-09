# rig-utf8

UTF-8 for [Rig](https://github.com/WoozChucky/rig), written in Rig and done by the book. It walks a text a code point at a time, says exactly where a text stops being well-formed, and writes code points back, from UTF-16's surrogate pairs too.

- **RFC 3629 to the byte.** It rejects overlong forms, surrogates (CESU-8's pairs included), sequences cut short, stray continuation bytes and anything past U+10FFFF. The tests try every code point, every sequence of one, two and three bytes, every four-byte lead and second byte, and all 2^20 surrogate pairs.
- **No silent U+FFFD.** A bad byte gives -1 and a size of 0, and a value UTF-8 can't encode appends nothing, so the program chooses what goes in its place: U+FFFD, `\ufffd`, or an error.
- **Exact positions.** `utf8_valid` gives the index of the first byte that starts no well-formed sequence, ready for an error message.
- **Never reads past the end.** A sequence's size is checked before any byte after its lead is read.
- **No allocation to read.** Only the two append procedures allocate, from the builder's or the array's own allocator.
- **Beside Basic.** No name clashes with Basic's own `utf8_decode`, `utf8_count` and `utf8_encode`, so a program imports both.
- **At compile time too,** in a `#run`, as at run time.
- **Small, and tested.** One module, `utf8`, over Basic, with 62 tests that `rig test` runs on Windows and Linux. [rig-json](https://github.com/WoozChucky/rig-json) reads and writes its strings with it.

It needs Rig 0.6.0 or later.

## Using it

A program adds it with `rig get https://github.com/WoozChucky/rig-utf8@TAG` and imports it with `#import "utf8";`; or copies this repository's `module.rig` and `src/` into a project's `modules/utf8/`.

```rig
#import "Basic";
#import "utf8";

main :: () {
    text := "día 😀";
    print("{} bytes, {} code points\n", text.count, utf8_code_points(text));

    index := 0;
    while index < text.count {
        code_point, size := utf8_next(text, index);
        if size == 0 { break; }     // a byte that starts no well-formed sequence
        print_code_point(code_point);
        print(", size {}\n", size);
        index += size;
    }

    // U+1F600 from its UTF-16 pair, D83D DE00, as a JSON escape writes it.
    b: String_Builder;
    builder_init(*b);
    utf8_append(*b, utf8_join_surrogates(0xD83D, 0xDE00));
    utf8_append(*b, 0xD800);        // a lone surrogate: appends nothing
    smile := builder_to_string(*b);
    builder_free(*b);
    print("{} ({} bytes)\n", smile, smile.count);
    free(smile.data);

    bytes := u8.[0x6F, 0x6B, 0xC0, 0xAF];   // "ok", then C0 AF: an overlong '/'
    view: []u8 = bytes;
    valid, at := utf8_valid(cast(string) view);
    print("valid: {}, stops at byte {}\n", valid, at);
}

// Writes a code point as Unicode does: U+, then 4 hex digits or more, upper case.
print_code_point :: (code_point: int) {
    digits: [8]u8;
    hex := format_int(digits, code_point, 16);
    print("U+");
    for hex.count..3 { print("0"); }
    for hex { print_byte(to_upper(it)); }
}
```

It prints:

```text
9 bytes, 5 code points
U+0064, size 1
U+00ED, size 2
U+0061, size 1
U+0020, size 1
U+1F600, size 4
😀 (4 bytes)
valid: false, stops at byte 2
```

## The API

These are the module's public names, all procedures; everything else is `#scope_module`, its own. A code point is an `int`.

### Reading

- `utf8_next :: (text: string, index: int) -> int, int`: the code point whose sequence starts at byte `index`, and its size in bytes, 1 to 4. A byte that starts no well-formed sequence gives -1 and 0, and so does an index outside `text`, which reads nothing. A loop that moves on by the size chooses what to do at 0: stop, or step over the byte. Stepping over one byte at a time and writing U+FFFD for each gives one U+FFFD per bad byte (E2 82 41 gives U+FFFD U+FFFD A), not one per maximal subpart, as the Unicode Standard recommends (U+FFFD A).
- `utf8_valid :: (text: string) -> bool, int`: whether all of `text` is well-formed, and the index of the first byte that starts no well-formed sequence, `text.count` when none does. The bytes before it are well-formed.
- `utf8_code_points :: (text: string) -> int`: how many code points a well-formed `text` holds; -1 when it isn't well-formed.
- `utf8_bom_size :: (text: string) -> int`: 3 when `text` starts with UTF-8's byte-order mark, EF BB BF; 0 when it doesn't.

### Writing

- `utf8_size :: (code_point: int) -> int`: the bytes a code point's sequence takes, 1 to 4; 0 for a value UTF-8 doesn't encode.
- `utf8_append :: (builder: *String_Builder, code_point: int) -> int`: appends the code point's sequence to a Basic `String_Builder`, and gives its size; a value UTF-8 doesn't encode appends nothing and gives 0, and the caller chooses what goes in its place.
- `utf8_append_array :: (array: *[..]u8, code_point: int) -> int`: the same, to a resizable array of bytes.

### Code points

- `utf8_is_scalar :: (code_point: int) -> bool`: whether UTF-8 encodes it: 0 to U+10FFFF, but for the surrogates, U+D800 to U+DFFF.
- `utf8_is_high_surrogate :: (unit: int) -> bool`, `utf8_is_low_surrogate :: (unit: int) -> bool`: whether a UTF-16 unit is the first of a pair, U+D800 to U+DBFF, or the second, U+DC00 to U+DFFF.
- `utf8_join_surrogates :: (high: int, low: int) -> int`: the code point a high surrogate then a low one stand for, U+10000 to U+10FFFF; -1 when they aren't a high and a low one.
- `utf8_split_surrogates :: (code_point: int) -> int, int`: the UTF-16 surrogate pair of a code point from U+10000 to U+10FFFF, high then low, as a JSON writer's `\u` escapes write it; -1 and -1 for a code point below U+10000 or a value that isn't a scalar value.

## How it behaves

- **Well-formed** is RFC 3629's (section 4) and the Unicode Standard's (Table 3-7): 00-7F alone; C2-DF, E0-EF or F0-F4, then one, two or three continuation bytes, 80-BF, the second narrower after four lead bytes. So `utf8_next` rejects, at the sequence's first byte: a continuation byte, 80-BF, which only continues a sequence; C0, C1 and F5-FF, which start nothing; a sequence cut short, by the text's end or by a byte that isn't a continuation one; an overlong form (C0 AF for `/`, E0 80-9F, F0 80-8F); a surrogate (ED A0-BF), alone or in CESU-8's pairs; and a code point past U+10FFFF (F4 90-BF). The size is checked before any byte after the lead is read, so nothing past a text's end is.
- **Writing** gives a scalar value's one sequence, the shortest. A surrogate, a negative value or one past U+10FFFF has none, so `utf8_append` and `utf8_append_array` append nothing and give 0, rather than U+FFFD: a JSON writer writes `\ufffd`, another program something else.
- **Basic** has UTF-8 procedures of its own, `utf8_decode`, `utf8_count` and `utf8_encode`, which read and write the same sequences but give U+FFFD for what is ill-formed. No name here is one of Basic's, so a program imports both and calls each by its name.
- **Memory:** only `utf8_append` and `utf8_append_array` allocate, growing the builder or the array they are given from its allocator; the rest read the text they are given and allocate nothing.
- **While compiling**, in a `#run`, everything works as at run time.

## Testing

The tests are `#test` procedures, which Rig's own runner, `rig test`, finds, runs and reports, each under Testing's memory debugger. One command runs them all, on Windows and Linux alike, from the repository's root:

```sh
rig test tests/main.rig           # all of them
rig test tests/main.rig read      # those whose name contains "read"
```

It builds `.build/main-test` (`main-test.exe` on Windows) in the current directory, runs it, and prints a line a test, `test_read_boundaries ... PASS (18 checks)`, each failure's place and what failed under its test, and the counts; its exit status is 1 when a test fails.

**Tests from outside** are those of `tests/main.rig`, a program that imports `utf8` (the repository's `rig.lock` says `module utf8`, so it finds the module at the root) and checks it as any program that imports it sees it, with what is too long for a unit test. Each file it loads holds one area's tests, named `test_AREA_WHAT`:

- `read.rig`: `utf8_next` on the first and last code point of each size, and on every kind of sequence it rejects;
- `valid.rig`: `utf8_valid` and where it stops, `utf8_code_points`, `utf8_bom_size`;
- `write.rig`: `utf8_size`, `utf8_append` and `utf8_append_array` on the boundary code points and on values UTF-8 doesn't encode;
- `code_point.rig`: `utf8_is_scalar`, the surrogate tests, `utf8_join_surrogates` and `utf8_split_surrogates`, and every one of the 2^20 surrogate pairs, joined, split back, written and read back;
- `exhaustive.rig`: every code point written and read back; every sequence of one, two and three bytes, and the four-byte ones of every first and second byte, read and checked against RFC 3629's rules written a second way;
- `compile_time.rig`: utf8 in `#run`s, whose results the tests check.

**Unit tests** are the `#test` procedures of `src/tests.rig`, part of the module, so they reach what is `#scope_module` too (`encode`, `is_surrogate`, the constants). They cover each procedure on its boundary code points and on each kind of sequence it rejects. `rig test tests/main.rig` runs them after the tests from outside, since `utf8` is the project's own module, each named after the module, `utf8.test_size`; `rig test .` runs them alone. `rig build` checks every test and leaves it out of a program.

## Continuous integration

`.github/workflows/ci.yml` runs the tests on Linux only, to keep the Actions minutes down; Windows is tested locally, with the same command, before each push. CI downloads the Rig release `RIG_VERSION` names, `rig-linux-x64.tar.gz`, checks it against the release's `SHA256SUMS`, unpacks it and runs `.rig/rig test tests/main.rig` with the `rig` it holds.

## Licence

MIT: see [LICENSE](LICENSE).
