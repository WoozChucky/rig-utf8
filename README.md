# rig-utf8

UTF-8 for [Rig](https://github.com/WoozChucky/rig): it reads a text a code point at a time, checks that a text is well-formed and says where it isn't, and writes code points, from UTF-16's surrogate pairs too, as RFC 3629 has them. It is one Rig module, `utf8`, written in Rig over Basic, which it imports, with Testing for its own tests, and nothing else. [rig-json](https://github.com/WoozChucky/rig-json) reads and writes its strings with it.

It needs **Rig 0.6.0**, which brings module scopes, libraries, and `#test` with the Testing module, which its unit tests are written with. Until 0.6.0 is released, it needs Rig built from `main`, at commit `e22bb2ec` or later, the first with `#test`.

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

The module has two kinds of tests.

**Unit tests** are the `#test` procedures of `src/tests.rig`, part of the module, so they reach what is `#scope_module` too (`encode`, `is_surrogate`, the constants). They cover each procedure on its boundary code points and on each kind of sequence it rejects, with Testing's checks and under its memory debugger. `rig build` checks them and leaves them out of a program; `rig test` runs them, from the repository's root:

```sh
rig test .                        # all of them
rig test . next                   # those whose name contains "next"
```

It builds `.build/utf8-test`, runs it, and prints a line a test, `utf8.test_size ... PASS (12 checks)`, a failure's place under its test, and the counts; its exit status is 1 when a test fails.

**Test programs** check the module from outside, as a program that imports it sees it, and hold what is too long for a unit test. Each program in `tests/` is a Rig program that imports `utf8` (the repository's `rig.lock` says `module utf8`, so the tests find the module at the root), runs its checks with Basic's memory debugger as the context's allocator, prints each failure and a line of counts, and exits with status 1 when a check fails or memory isn't freed.

- `read.rig`: `utf8_next` on the first and last code point of each size, and on every kind of sequence it rejects;
- `valid.rig`: `utf8_valid` and where it stops, `utf8_code_points`, `utf8_bom_size`;
- `write.rig`: `utf8_size`, `utf8_append` and `utf8_append_array` on the boundary code points and on values UTF-8 doesn't encode;
- `code_point.rig`: `utf8_is_scalar`, the surrogate tests, `utf8_join_surrogates` and `utf8_split_surrogates`, and every one of the 2^20 surrogate pairs, joined, split back, written and read back;
- `exhaustive.rig`: every code point written and read back; every sequence of one, two and three bytes, and the four-byte ones of every first and second byte, read and checked against RFC 3629's rules written a second way;
- `compile_time.rig`: utf8 in `#run`s.

To run the unit tests, then build and run every test program, from anywhere:

```sh
tests/run.sh                      # Linux; RIG=path/to/rig tests/run.sh for another rig
```

```powershell
pwsh tests/run.ps1                # Windows; -Rig path\to\rig.exe for another rig
```

The test programs are built into `build/tests/`, from the repository's root.

## Continuous integration

`.github/workflows/ci.yml` runs the tests, `tests/run.sh`, on Linux only, to keep the Actions minutes down; Windows is tested locally, with `tests/run.ps1`, before each push. Until Rig 0.6.0 is released, CI builds Rig from its repository at the commit `RIG_COMMIT` names (with Rig's own `scripts/get_llvm.sh` and `build.sh release`), caching LLVM and the built compiler. Once a release is out, the steps from "Check Rig out" to "Build Rig" can be replaced by a download of the release's archive, `rig-linux-x64.tar.gz`, and its unpacking, with `RIG` naming the `rig` it holds.

## Licence

MIT: see [LICENSE](LICENSE).
