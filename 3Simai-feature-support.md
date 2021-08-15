The following are 3Simai features that MaiConverter currently supports. Checklist based from xen0n's [maidata-rs](https://github.com/xen0n/maidata-rs)

Metadata field support
======================

| Field | Parse support | Implementation details |
| --- | --- | --- |
| title | :heavy_check_mark: | SimaiTransformer returns the value but it's only used in parse_file_str function |
| artist | :heavy_check_mark: | SimaiTransformer returns the value but it's never used |
| smsg | :heavy_check_mark: | Ignored |
| des | :heavy_check_mark: | Ignored |
| freemsg | :heavy_check_mark: | Ignored |
| first | :heavy_check_mark: | Ignored |
| PVStart (Unknown extension) | :heavy_check_mark: | Ignored |
| PVEnd (Unknown extension) | :heavy_check_mark: | Ignored |
| wholebpm | :heavy_check_mark: | Ignored |
| level | :heavy_check_mark: | SimaiTransformer returns the value but it's only used in parse_file_str function |
| chart | :heavy_check_mark: | See list below |
| amsg_first | :heavy_check_mark: | Ignored |
| amsg_time | :heavy_check_mark: | Ignored |
| amsg_content | :heavy_check_mark: | Ignored |
| demo_seek (MaiPad PLUS extension) | :heavy_check_mark: | Ignored |
| demo_len (MaiPad PLUS extension) | :heavy_check_mark: | Ignored |

Chart feature support
=====================

* [x] BPM `(float)`
* [x] beat divisor `{4}`
    - [x] normal spec `{4}`
    - [ ] absolute duration spec `{#0.25}`
* [x] end mark `E`
* [x] TAP `B,`
    - [x] simplified BOTH/EACH TAP form (`16` `38` etc.; `123` and such are also allowed)
    - [x] BREAK modifier `Bb,`
    - [x] EX modifier `Bx`, `Bex`
    - [x] star-shape modifier `B$,` `Bb$, B$b,` `B$$,`
* [x] HOLD `Bh[length],`
    - [x] EX modifier `Bxh[length]`, `Bex[length]`
    - [x] normal duration spec `[x:y]`
    - [ ] absolute duration spec `[#float]`
    - [x] instant hold note `Bh,` `Bh[0:0]`
* [x] SLIDE `FxE[length],`
    - [x] all track pattern `- ^ < > v p q s z pp qq V w`
    - [x] multiple tracks sharing one start `1-3[4:1]*-4[4:1]`
    - [x] BREAK modifier `1b-3[4:1],`
    - [x] EX modifier `1x-3[4:1],` `1ex-3[4:1],` 
    - [x] tapless modifiers `? ! $`
    - [x] star tap note to regular tap note modifier `@`
    - [x] arbitrary slide delay `FxE[BPM#length]`
    - [ ] absolute duration specs
        - [ ] `[#1.5]`
        - [ ] `[160#2]`
        - [ ] `[3##1.5]`
    - [x] instant slide note `1-3[0:0]`
* [x] BOTH/EACH `note/note,`
    - [x] arbitrary number of concurrent notes allowed
    - [x] pseudo both/each ``note`note``
    - [x] both/each with fake note `3/0`
