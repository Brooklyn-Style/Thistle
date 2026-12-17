<h1 align="center">Thistle</h1>

<p align="center">
<img src="https://github.com/Brooklyn-Style/Thistle/blob/main/images/heatmap.png" width="60%">
</p>
  
```
  j g c d v  * ' u o y
q l s t h b  ^ n e a i ?
  p f w m k  & # , . z
          \  ␣

Magic Keys: \ * ^ & #
```

**Thistle** is a high-inroll layout powered by AutoHotkey. It achieves extremely low SFBs and SFSs through its use of context-based magic rules. Thumb keys are recommended, though not required. You can try the base layout on [Keyboard Layout Try Out](https://keyboard-layout-try-out.pages.dev/?l0r0=q+w+e+r+t++y+u+i+o+p&l0r1=a+s+d+f+g++h+j+k+l+%3B+%27&l0r2=z+x+c+v+b++n+m+%2C+.+%2F&l1r0=j+g+c+d+v++*+%27+u+o+y+&l1r1=l+s+t+h+b++%5E+n+e+a+i+%3F&l1r2=p+f+w+m+k++%26+r+%2C+.+z&z=z).


> By default, `Q` outputs `QU`, `\` outputs `R`, and `X` is accessed via a combo.
>
> "Magic" is used as a catch-all term for any context-dependent output. The notation `ab → ac` means that typing `ab` will output `ac`.

Its name comes from the `LSTH` home keys and is an homage to the [Vylet](https://github.com/MightyAcas/vylet "Vylet") keyboard layout.

## Table of Contents
- [Glossary](glossary.md)
- [Design](#design)
  - [Left Half](#left-half)
  - [Right Half](#right-half)
  - [Combos](#combos)
- [Magic](#magic)
  - [Overview](#overview)
  - [Rules](#rules)
- [Stats](#stats)
- [Acknowledgements](#acknowledgements)

---

## Design

### *<ins>Left Half</ins>*
- The `LSTH` home keys maximize inrolls, especially with `L` on the pinky, as it pairs with almost every letter
- The `PGFCW` arrangement optimizes for SFSs and ensures that there are keys available for magic rolls (e.g., `pw → pl`, `gc → gl`)
- `M` doubles as a repeat key for this half
- The `VBK` column keeps lateral stretches low
- `D` on the top row allows for easy alt-fingering of the other index keys before or after it
- `J` and `Q` minimize pinky movement
- `\` magic reduces SFSs and redirects (e.g., `bla\e → blame`, `gh\ → ght`)

### *<ins>Right Half</ins>*
- The `UE, OA, I` vowel block is used for the `ou` and `ae → ai` inrolls
- `N` and `#` magic maximize rolling, as they both heavily pair with the vowels (e.g., `in`, `a# → ar`)
- The `*^&'` index keys reduce SFBs and outrolls (e.g., `i* → iz`, `a^ → ay`, `e&p → emp`, `u' → ue`)
- `Y` frees up a spot for a low-usage letter on the left pinky, with minimal drawbacks
- `,.?` nearly retain their QWERTY positions, only moving `?` to keep the majority of pinky movement on two rows
- `Z` doubles as a low-usage magic key (e.g., `sz → sy`)
- `Space` on the right thumb limits same-hand spacegrams, despite creating a 40/60 workload split

### *<ins>Combos</ins>*
- `Q` + `\` → `Q`, bypassing the default `QU` output
- `J` + `\` → `J`, bypassing the magic timeout window
- `L` + `\` → `N`, avoiding `N → vowel` outrolls
- `W` + `\` → `Z`, avoiding `Z → vowel` 3rolls
- `H` + `\` → `X`, covering standalone `X`s not handled by magic

## Magic

### *<ins>Overview</ins>*
- All outputs are 1:1 to stay closer to normal typing
- An input buffer stores every character and gets cleared when pressing `Space` or `Escape`
- Each rule is context-dependent, allowing a single key to produce different letters even after the same preceding key (e.g., `te# → tea`, while `afte# → after`)
- Multiple rules can be chained back-to-back to improve comfort (e.g., `e#lhy → early`)

### *<ins>Rules</ins>*
- Potential collisions are checked using the [Merriam-Webster Word Finder](https://www.merriam-webster.com/wordfinder) (e.g., `bef → bev`: `before` vs `beverage`)
- Index keys are favored for their low conflict rates, while the left thumb acts as a fallback when they do occur
- SFB and SFS rules on the left half roughly follow a predictable row-based pattern:

| Prior Row | `H` Output | `B` Output | `\` Output | Example |
| :---: | :---: | :---: | :---: | :---: |
| Top | Home | Bottom | `B` | `g_h → g_s`, `g_b → g_f`, `g_\ → g_b` |
| Home | Top | Bottom | `B` | `s_h → s_g`, `s_b → s_f`, `s_\ → s_b` |
| Bottom | Home | Top | `B` | `f_h → f_s`, `f_b → f_g`, `f_\ → f_b` |

<details>
<summary><strong>General</strong></summary>

| | Default | Context | Output | Example |
| :---: | :---: | :---: | :---: | :---: |
| `Q` | `QU` | - | - | - |
| `J` | `J` | Vowel <br> `\` used | `X` <br> `B` | `tejt` → `text` <br> `g\aj` → `grab`
| `P` | `P` | Vowel roll | `N` | `ruip` → `ruin`
| `M` | `M` | Left half consonant | `repeat` | `ofm` → `off`
| `\` | `R` | Vowel and left pinky used | `X` | `rela\` → `relax`
| `*` | `X` | Vowel <br> `O` <br> Vowel at word end | `Z` <br> `Y` <br> Punctuation SFB fix | `qui*` → `quiz` <br> `bo*` → `boy` <br> `you*` → `you,`
| `^` | One-Shot `Shift` | `E` at/near word start <br> `AIU` <br> `O` <br> `AE` or consonant at word end | `X` / `R` <br> `X` <br> `O` <br> `Y` | `e^` → `ex`/`te^m` → `term` <br> `fi^` → `fix` <br> `bo^k` → `book` <br> `wa^` → `way`/`happ^` → `happy`
| `&` | `Escape` | Vowel | `M` | `e&` → `em`
| `N` | `N` | Consonant at word start <br> Consonant | `Y` <br> `repeat` | `tnpe` → `type` <br> `litnle` → `little`
| `#` | `Backspace` | `E` at/near word start <br> Vowel <br> Word end | `A` <br> `R` <br> `S` | `e#t → eat` / `be#ch → beach` <br> `a#` → `ar` <br> `word#` → `words`
| `Y` | `Y` | Consonant | `E` | `kyep` → `keep`
| `Z` | `Z` | Consonant | `Y` | `sznc` → `sync`
| `?` | `?` | When shifted | `/` | -
</details>

<details>
<summary><strong>SFB</strong></summary>

<br>

Exceptions to the aforementioned prior-row pattern:

- Same-key bigrams
- Base bigram conflicts
- Higher-priority rule overrides
- Index context keys

```
┌─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┐
│         │         │         │         │         │         │         │         │         │         │
│         │ g# → gs │ cd → ct │ dg → dv │         │         │         │ u' → ue │ oi → oa │ y' → yi │
│         │ gb → gf │ cb → cw │ db → dd │ v\ → vv │ *\ → *z │         │ u* → u, │ o* → o. │ y* → yz │
│         │ gm → gg │ cm → cc │         │         │         │         │ u# → uu │ o^ → oo │ y* → y? │
│         │         │         │         │         │         │         │         │         │         │
├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┐
│         │         │         │         │         │         │         │         │         │         │ ?n → ?! │
│ lh → lp │ sh → sg │ t^ → tc │ h\ → hd │ b\ → bv │         │ nl → n' │ e' → eu │ a' → ao │ i* → iz │ ?h → ?? │
│ l\ → lq │ sb → sf │ tb → tw │ h\ → hm │ bn → bb │         │ nj → nr │ e* → e, │ a* → a. │ i* → i? │         │
│ lm → ll │ sm → ss │ tm → tt │ h\ → hv │         │         │ n\ → nn │ ez → ee │ az → aa │ i^ → ii │ !n → !? │
│         │         │         │ h\ → hb │         │         │         │         │         │         │ !h → !! │
├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┘
│         │         │         │         │         │         │         │         │         │         │
│ pw → pl │ f# → fs │ wh → wt │ m\ → mh │         │         │ #j → #n │         │         │         │
│ pm → pp │ fb → fg │ wb → wc │ m\ → mv │ k\ → kk │ &h → &n │ #\ → #r │         │ .h → .. │ z# → zi │
│         │ fm → ff │         │         │         │         │         │         │         │         │
│         │         │         │         │         │         │         │         │         │         │
└─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┘
```
</details>

<details>
<summary><strong>SFS</strong></summary>

```
            ┌───────────┬───────────┬───────────┬───────────┬───────────┐
            │ j_h → j_l │ g_h → g_s │ c_h → c_t │           │           │
            │ j_b → j_p │ g_b → g_f │ c_b → c_w │ d_\ → d_b │ v_\ → v_b │
            │ j_\ → j_b │ g_\ → g_b │ c_\ → c_b │           │           │
┌───────────┼───────────┼───────────┼───────────┼───────────┼───────────┤
│ q_h → q_l │ l_h → l_p │ s_h → s_g │ t_h → t_c │ h_j → h_v │ b_j → b_v │
│ q_m → q_p │ l_\ → l_q │ s_b → s_f │ t_b → t_w │ h_w → h_k │ b_p → b_k │
│           │           │ s_\ → s_b │ t_\ → t_b │ h_\ → h_b │           │
└───────────┼───────────┼───────────┼───────────┼───────────┼───────────┤
            │ p_h → p_l │ f_h → f_s │ w_h → w_t │ m_j → m_v │           │
            │ p_b → p_j │ f_b → f_g │ w_b → w_c │ m_w → m_k │ k_\ → k_b │
            │p_\ → p_b/q│ f_\ → f_b │ w_\ → w_b │ m_\ → m_b │           │
            └───────────┴───────────┴───────────┴───────────┴───────────┘
```
</details>

<details>
<summary><strong>Other</strong></summary>

```
┌─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┐
│         │         │         │         │         │         │         │         │         │         │
│         │ gc → gl │ cg → cq │         │         │         │         │ u^ → ua │ o\ → oz │ yn → ye │
│         │ gh → gs │ cb → ck │ dc → dw │         │         │         │ u\ → uy │ o* → oy │ y# → ya │
│         │ gb → gn │ c# → ck │         │         │         │         │         │ o' → oi │ yl → y' │
│         │ g\ → gm │         │         │         │         │         │         │ oy → o' │         │
├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┐
│         │ sl → sq │         │         │         │         │         │         │         │         │         │
│ ld → lr │ sd → sn │         │         │         │         │         │ eh → er │ ae → ai │         │ ?# → ?" │
│ l\ → lm │ sb → sp │ t\ → tm │         │ bg → bn │         │         │ e\ → ey │ ai → ae │ i^ → i' │ !# → !" │
│ l# → lk │ s\ → sm │         │         │         │         │         │         │         │         │         │
│         │ s\ → sl │         │         │         │         │         │         │         │         │         │
├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┘
│         │         │         │         │         │         │         │         │         │         │
│ pb → pn │         │ wm → wh │         │         │         │         │ ,# → ui │         │         │
│ p\ → pm │ fw → fl │ wm → wl │ m\ → ml │ kp → kn │         │         │ ,# → ," │ .# → ." │         │
│         │         │ w# → wk │         │         │         │         │         │         │         │
│         │         │         │         │         │         │         │         │         │         │
└─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┘
```
</details>

<details>
  <summary><h2>Stats</h2></summary>

Without repeat or magic

[Layout Playground](https://o-x-e-y.github.io/layouts/playground/index.html "Layout Playground"):

<img src="https://github.com/Brooklyn-Style/Thistle/blob/main/images/Layoutplayground.jpg" width="70%">

[Cyanophage](https://cyanophage.github.io/playground.html?layout=jgcdv%3D%27uoy-lsthbxneai%2Fpfwmk%3Br%2C.z%5C*q&mode=ergo&lan=english&thumb=l "View on Cyanophage"):

<img src="https://github.com/Brooklyn-Style/Thistle/blob/main/images/Cyanophage.jpg" width="80%">

</details>

---

## Acknowledgements

### *<ins>Inspirations</ins>*
- [Saiga](https://github.com/RusDoomer/saiga "Saiga") for the general layout structure
- [Hands Down](https://sites.google.com/alanreiser.com/handsdown/home/hands-down-neu "Hands Down") for using alphas as magic keys
- [Afterburner](https://blog.simn.me/posts/2025/afterburner/ "Afterburner") for SFS magic

### *<ins>Tools</ins>*
- The [Keyboard Layouts Google Doc](https://docs.google.com/document/d/1W0jhfqJI2ueJ2FNseR4YAFpNfsUM-_FlREHbpNGmC2o "Keyboard Layouts Google Doc") for design knowledge
- The [Layout Playground](https://o-x-e-y.github.io/layouts/playground/index.html "Layout Playground") analyzer for drag and drop letter swaps and their resulting stats
- [Cyanophage's](https://cyanophage.github.io "Cyanophage Analyzer") analyzer for more stats
- The [KeySolve](https://va1orance.github.io/keysolve-web/ "KeySolve") analyzer for the heatmap

<details>
 <summary><strong>Past Iterations</strong></summary>

<br>

Changes are highlighted on the right

```
  j o u r ~  k d l f b
? i a e n ~  w h t c s q
  ' . , x z  y m p g v
```
```
  j o u r z  k d l b f       ~ ~ ~ ~ z  ~ ~ ~ b f
? i a e n x  w h t c s q   ~ ~ ~ ~ ~ x  ~ ~ ~ ~ ~ ~
  ' . , # ~  y m p g v       ~ ~ ~ # ~  ~ ~ ~ ~ ~
```
```
j o u r '  v w l d b     ~ ~ ~ ~ '  v w ~ d b
i a e n x  y h t c s q   ~ ~ ~ ~ x  y ~ ~ ~ ~ ~
? . , # z  k m p f g     ? ~ ~ ~ z  k ~ ~ f g
```
```
j o u r '  k w c f b     ~ ~ ~ ~ ~  k ~ c f ~
i a e n x  y h t l s q   ~ ~ ~ ~ ~  ~ ~ ~ l ~ ~ 
? . , # z  v m d p g     ~ ~ ~ ~ ~  v ~ d p ~
```
```
j o u r '  v d c p w     ~ ~ ~ ~ ~  v d ~ p w
i a e n x  y h t l s q   ~ ~ ~ ~ ~  ~ ~ ~ ~ ~ ~ 
? . , # z  k m g f b     ~ ~ ~ ~ ~  k ~ g f b
```
```
  j o u r '  v d c p b       ~ ~ ~ ~ ~  ~ ~ ~ ~ b
? i a e n x  y h t l s q   ? ~ ~ ~ ~ ~  ~ ~ ~ ~ ~ ~ 
  , . ~ # z  k m w f g       , . ~ ~ ~  ~ ~ w ~ g
```
```
  , o u # '  v d c p g       , ~ ~ # ~  ~ ~ ~ ~ g
? i a e n x  y h t s l q   ~ ~ ~ ~ ~ ~  ~ ~ ~ s l ~ 
  j . ~ r z  k m w f b       j ~ ~ r ~  ~ ~ ~ ~ b
```
```
  j o u r '  v d c g p       j ~ ~ r ~  ~ ~ ~ g p
? i a e n x  y h t s l q   ~ ~ ~ ~ ~ ~  ~ ~ ~ ~ ~ ~ 
  * . , # z  k m w f b       * ~ , # ~  ~ ~ ~ ~ ~
```
```
  p g c d v  ' r u o j
q l s t h y  x n e a i ?          [mirrored]
  b f w m k  z # , . * 
```

```
  p g c d v  ' ^ u o j       ~ ~ ~ ~ ~  ~ ^ ~ ~ ~
q l s t h y  x n e a i ?   ~ ~ ~ ~ ~ ~  ~ ~ ~ ~ ~ ~
  b f w m k  z # , . *       ~ ~ ~ ~ ~  ~ # ~ ~ ~
```

```
  p g c d v  ' z u o j       ~ ~ ~ ~ ~  ~ z ~ ~ ~
q l s t h y  ^ n e a i ?   ~ ~ ~ ~ ~ ~  ^ ~ ~ ~ ~ ~
  b f w m k  x # , . *       ~ ~ ~ ~ ~  x ~ ~ ~ ~
```

```
  p g c d v  z ' u o j       ~ ~ ~ ~ ~  z ' ~ ~ ~
q l s t h y  ^ n e a i ?   ~ ~ ~ ~ ~ ~  ~ ~ ~ ~ ~ ~
  b f w m k  & # , . *       ~ ~ ~ ~ ~  & ~ ~ ~ ~
```

```
  j g c d v  z ' u o y       j ~ ~ ~ ~  ~ ~ ~ ~ y
q l s t h b  ^ n e a i ?   ~ ~ ~ ~ ~ b  ~ ~ ~ ~ ~ ~
  p f w m k  * # , . x       p ~ ~ ~ ~  * ~ ~ ~ x
```

```
  j g c d v  * ' u o y       ~ ~ ~ ~ ~  * ~ ~ ~ ~
q l s t h b  ^ n e a i ?   ~ ~ ~ ~ ~ ~  ~ ~ ~ ~ ~ ~
  p f w m k  & # , . z       ~ ~ ~ ~ ~  & ~ ~ ~ z
```
</details>
