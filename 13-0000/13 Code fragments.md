<a name="idtop"></a><!-- 🟢TOP OF PAGE - MARKER  (BLANK LINE BELOW)   -->

<img width="896px" src="./ps-github-wiki-logo.svg" alt="PAL Logo showing Wiki Documentation heading"><!-- 🟢TOP OF PAGE - LOGO IMAGE -->
<p align="right"><img height="18" src="https://img.shields.io/badge/Web_ID-1300--ecg-blue"></p>      <!-- 🟢TOP OF PAGE - WEB ID     --> 

# 13<!--        🟥H1🟥--><img width="087" height="1" src="https://psop.uk/wi-s" alt="Spacer">Code fragments

GitHub, being a software development platform, needs some mechanism for allowing code to be displayed. Since code languages often include formatting characters within the various syntax arrangements, it is necessary that GitHub displays any code fragments exactly as they are entered without interpreting the various dashes, dots and backslashes as text formatting commands. 

I.e. it displays code fragments in the literal sense: exactly as they are entered. 

GitHub supports such code fragments, these can be displayed at a basic level (simply as code fragments without any coloration), they can also be displayed with syntax highlighting<a name="rn-01" href="#fn-01"><!-- 🟨FOOTNOTE LINK🟨--><sup>💠1</sup></a> (for known languages).

It also allows framed or fenced code highlights (these are large blocks of code that can cover several lines), again these can contain syntax highlighting.

**[:arrow_up: Top](#idtop)**<!-- END OF SECTION - LINK TO TOP🔽🔽(BLANK LINE ABOVE) -->
<HR>                        <!-- END OF SECTION - SEPARATING LINE                    -->
<br>                        <!-- END OF SECTION - PADDING    🔼🔼(BLANK LINE BELOW) -->

## 13.1<!--     🟥H2🟥--><img width="080" height="1" src="https://psop.uk/wi-s" alt="Spacer">Inline code

Inline code fragments can be inserted by surrounding the code with a single backtick character (\`). On a UK keyboard, the backtick is usually the key to the right of the number `1` key (immediately below the `esc` key).

The Markdown and HTML is as follows:

<table name="t-13-01" align="center"><!-- 🔴🟢🔵TABLE START🔽🔽(BLANK LINE ABOVE) -->
<!-- TOP & WIDTH --><tr><th width="850" align="right"><sup>Markdown, HTML equivalence and GitHub output
                    </sup></th></tr>
<!-- Header row --> <tr><!-- MARKDOWN HEADER 🔴🔴🔴 -->
                        <th align="left">${\large \color{#0050C0}\text{M\ A\ R\ K\ D\ O\ W\ N}}$ 🔽</th>
                    </tr>
<!-- MD row -->    <tr><td align="left"><br><!-- 🔴MARKDOWN BELOW🔴 -->

```md
The print command is `printf` in C.
```
<p> </p></td></tr><!-- MARKDOWN END OF ROW   🔴🔴🔴 -->
<!-- Header row --> <tr><!-- HTML HEADER     🟢🟢🟢 -->
                        <th align="left">${\large \color{#00C050}\text{H\ T\ M\ L}}$ 🔽</th>
                    </tr>
<!-- HTML row -->   <tr><td align="left"><br><!-- 🟢HTML BELOW🟢 -->

```html
The print command is <code>printf</code> in C
```
<p> </p></td></tr><!-- HTML END OF ROW       🟢🟢🟢 -->
<!-- Header row --> <tr><!-- GITHUB HEADER   🔵🔵🔵 -->
                        <th align="left">${\large \color{#B00000}\text{G\ I\ T\ H\ U\ B}\space\ \space\text{O\ U\ T\ P\ U\ T}}$ 🔽</th>
                    </tr>
<!-- GIT row -->    <tr><td align="left"><!-- 🔵GITHUB OUTPUT BELOW (BLANK LINE BELOW)🔵 -->

The print command is `printf` in C.

</td></tr><!-- 🔵GITHUB END (BLANK LINE ABOVE)🔵🔵🔵 -->
<!-- CAPTION -->    <tr><th align="left"><sup>
<!-- CAPTION TEXT -->Table 13.1 &mdash; An inline code fragment
                    </sup></th></tr>
</table>                             <!-- 🟥🟩🟦TABLE END  🔼🔼(BLANK LINE BELOW) -->

The code is displayed in a monospaced font (in this case Consolas) in a grey rounded rectangle `rgb: (240,241,242) #F0F1F2`. The font colour is the same as body text: `rgb: (31,35,40) #1F2328`.

With the HTML, the `<code>` tag carries out the same function as the backtick character in Markdown.

The `<code>` tag is always used for HTML inline code fragments (it does not need the `<pre>` tag discussed in the following section).

**[:arrow_up: Top](#idtop)**<!-- END OF SECTION - LINK TO TOP🔽🔽(BLANK LINE ABOVE) -->
<HR>                        <!-- END OF SECTION - SEPARATING LINE                    -->
<br>                        <!-- END OF SECTION - PADDING    🔼🔼(BLANK LINE BELOW) -->

## 13.2<!--     🟥H2🟥--><img width="077" height="1" src="https://psop.uk/wi-s" alt="Spacer">Code blocks

There are several ways to display code blocks in Markdown, some are more precise than others.

The simplest mechanism to display a block of code is to indent each line be at least four spaces *(depending on the text editor, this is sometimes done with the tab key)*:

<table name="t-13-02" align="center"><!-- 🔴🟢🔵TABLE START🔽🔽(BLANK LINE ABOVE) -->
<!-- TOP & WIDTH --><tr><th width="850" align="right"><sup>Markdown, HTML equivalence and GitHub output
                    </sup></th></tr>
<!-- Header row --> <tr><!-- MARKDOWN HEADER 🔴🔴🔴 -->
                        <th align="left">${\large \color{#0050C0}\text{M\ A\ R\ K\ D\ O\ W\ N}}$ 🔽</th>
                    </tr>
<!-- MD row -->    <tr><td align="left"><br><!-- 🔴MARKDOWN BELOW🔴 -->

```md
    #include <stdio.h>

    int main() {
        printf("Hello World");
        return 0;
    }
```
<p> </p></td></tr><!-- MARKDOWN END OF ROW   🔴🔴🔴 -->
<!-- Header row --> <tr><!-- HTML HEADER     🟢🟢🟢 -->
                        <th align="left">${\large \color{#00C050}\text{H\ T\ M\ L}}$ 🔽</th>
                    </tr>
<!-- HTML row -->   <tr><td align="left"><br><!-- 🟢HTML BELOW🟢 -->

```html
<pre><code>#include <stdio.h>

int main() {
    printf("Hello World");
    return 0;
}
</code></pre>
```
<p> </p></td></tr><!-- HTML END OF ROW       🟢🟢🟢 -->
<!-- Header row --> <tr><!-- GITHUB HEADER   🔵🔵🔵 -->
                        <th align="left">${\large \color{#B00000}\text{G\ I\ T\ H\ U\ B}\space\ \space\text{O\ U\ T\ P\ U\ T}}$ 🔽</th>
                    </tr>
<!-- GIT row -->    <tr><td align="left"><!-- 🔵GITHUB OUTPUT BELOW (BLANK LINE BELOW)🔵 -->

    #include <stdio.h>

    int main() {
        printf("Hello World");
        return 0;
    }

</td></tr><!-- 🔵GITHUB END (BLANK LINE ABOVE)🔵🔵🔵 -->
<!-- CAPTION -->    <tr><th align="left"><sup>
<!-- CAPTION TEXT -->Table 13.2 &mdash; A simple code fragment
                    </sup></th></tr>
</table>                             <!-- 🟥🟩🟦TABLE END  🔼🔼(BLANK LINE BELOW) -->

The code is again displayed in a monospaced font (in this case Consolas) in a grey rounded rectangle (see the previous section for colour details). 

The clipboard icon (highlighted) allows the code to be copied verbatim for pasting into some other editor.

With the HTML, the `<pre><code>` at the start informs the browser that what follows is to be rendered in a monospaced font and that spaces must be displayed (the `<pre>` tag does this) and that the content is a fragment of computer code (the `<code>` tag).

Technically, the `<code>` tag is for information only, the `<pre>` tag does everything we need; but syntactically `<pre><code>` is the correct format.

The `<pre><code>` is on the same line as the first line of the code, this stops additional line-breaks being inserted before the code fragment.

> [!IMPORTANT]<!-- IMPORTANT ALERT -->
> **GitHub will add a scrollbar to a code fragment if a line is too long to be displayed, there is nothing you can do about this *(no way to force it to wrap long lines)*, it is the way GitHub does it.**

**[:arrow_up: Top](#idtop)**<!-- END OF SECTION - LINK TO TOP🔽🔽(BLANK LINE ABOVE) -->
<HR>                        <!-- END OF SECTION - SEPARATING LINE                    -->
<br>                        <!-- END OF SECTION - PADDING    🔼🔼(BLANK LINE BELOW) -->

### 13.2.1<!--  🟥H3🟥--><img width="071" height="1" src="https://psop.uk/wi-s" alt="Spacer">Preferred mechanism for code blocks

Although indenting code by four spaces forces GitHub to interpret the text as code, it is not the preferred mechanism for doing so. Using tabs and spaces can be a bit hit and miss.

The preferred mechanism for Markdown code fragments is to surround the block with three backtick characters (` ``` `). This is unambiguous and clearly marks the text as a code fragment. This is the preferred format for the previous example:

<table name="t-13-03" align="center"><!-- 🔴🟢🔵TABLE START🔽🔽(BLANK LINE ABOVE) -->
<!-- TOP & WIDTH --><tr><th width="850" align="right"><sup>Markdown and GitHub output
                    </sup></th></tr>
<!-- Header row --> <tr>
                        <th align="left">${\large \color{#0050C0}\text{M\ A\ R\ K\ D\ O\ W\ N}}$ 🔽</th>
                    </tr>
<!-- MD row -->     <tr><td align="left"><br><!-- 🔴MARKDOWN BELOW🔴 -->

````md
```
#include <stdio.h>

int main() {
    printf("Hello World");
    return 0;
}
```
````
<p> </p></td></tr><!-- 🔴MARKDOWN END OF ROW🔴 -->
<!-- Header row --> <tr>
                        <th align="left">${\large \color{#B00000}\text{G\ I\ T\ H\ U\ B}\space\ \space\text{O\ U\ T\ P\ U\ T}}$ 🔽</th>
                    </tr>
<!-- GIT row -->    <tr><td align="left" valign="top"><!-- 🔵GITHUB OUTPUT BELOW (BLANK LINE BELOW)🔵 -->

```
#include <stdio.h>

int main() {
    printf("Hello World");
    return 0;
}
```

</td></tr><!-- 🔵GITHUB OUTPUT END (BLANK LINE ABOVE)🔵 -->
<!-- CAPTION -->    <tr><th align="left"><sup>
<!-- CAPTION TEXT -->Table 13.3 &mdash; Preferred Markdown for a code fragment
</table>                             <!-- 🟥🟩🟦TABLE END  🔼🔼(BLANK LINE BELOW) -->

With this mechanism leading spaces are not required.

**Each set of backticks must be on its own blank line.**

> [!NOTE]<!-- NOTE ALERT -->
> *Using three backtick characters* (` ``` `) *works just like the single backtick* (<code>`</code>) *when used with inline code fragments.*

To escape the triple backticks discussed in the previous section, wrap then in quadruple backticks:

<table name="t-13-04" align="center"><!-- 🔴🟢🔵TABLE START🔽🔽(BLANK LINE ABOVE) -->
<!-- TOP & WIDTH --><tr><th width="850" align="right"><sup>Markdown and GitHub output
                    </sup></th></tr>
<!-- Header row --> <tr>
                        <th align="left">${\large \color{#0050C0}\text{M\ A\ R\ K\ D\ O\ W\ N}}$ 🔽</th>
                    </tr>
<!-- MD row -->     <tr><td align="left"><br><!-- 🔴MARKDOWN BELOW🔴 -->

`````md
````
```
#include <stdio.h>

int main() {
    printf("Hello World");
    return 0;
}
```
````
`````
<p> </p></td></tr><!-- 🔴MARKDOWN END OF ROW🔴 -->
<!-- Header row --> <tr>
                        <th align="left">${\large \color{#B00000}\text{G\ I\ T\ H\ U\ B}\space\ \space\text{O\ U\ T\ P\ U\ T}}$ 🔽</th>
                    </tr>
<!-- GIT row -->    <tr><td align="left" valign="top"><!-- 🔵GITHUB OUTPUT BELOW (BLANK LINE BELOW)🔵 -->

````
```
#include <stdio.h>

int main() {
    printf("Hello World");
    return 0;
}
```
````

</td></tr><!-- 🔵GITHUB OUTPUT END (BLANK LINE ABOVE)🔵 -->
<!-- CAPTION -->    <tr><th align="left"><sup>
<!-- CAPTION TEXT -->Table 13.4 &mdash; Escaping three backticks
</table>                             <!-- 🟥🟩🟦TABLE END  🔼🔼(BLANK LINE BELOW) -->


*How to escape four backticks? You guessed it, use five — **now it just gets silly.***

**[:arrow_up: Top](#idtop)**<!-- END OF SECTION - LINK TO TOP🔽🔽(BLANK LINE ABOVE) -->
<HR>                        <!-- END OF SECTION - SEPARATING LINE                    -->
<br>                        <!-- END OF SECTION - PADDING    🔼🔼(BLANK LINE BELOW) -->

## 13.3<!--     🟥H2🟥--><img width="077" height="1" src="https://psop.uk/wi-s" alt="Spacer">Syntax highlighting

Syntax highlighting is used to colour certain aspects of the programming language to make the text more readable and easier to understand.

Syntax highlighting is only possible with GitHub Markdown (there is no HTML equivalent that works with GitHub).

The above code fragment looks like this with GitHub syntax highlighting (it is written in the C programming language):

<table name="t-13-05" align="center"><!-- 🔴🟢🔵TABLE START🔽🔽(BLANK LINE ABOVE) -->
<!-- TOP & WIDTH --><tr><th width="850" align="right"><sup>Markdown and GitHub output
                    </sup></th></tr>
<!-- Header row --> <tr>
                        <th align="left">${\large \color{#0050C0}\text{M\ A\ R\ K\ D\ O\ W\ N}}$ 🔽</th>
                    </tr>
<!-- MD row -->     <tr><td align="left"><br><!-- 🔴MARKDOWN BELOW🔴 -->

````md
```c
#include <stdio.h>

int main() {
    printf("Hello World");
    return 0;
}
```
````

<p> </p></td></tr><!-- 🔴MARKDOWN END OF ROW🔴 -->
<!-- Header row --> <tr>
                        <th align="left">${\large \color{#B00000}\text{G\ I\ T\ H\ U\ B}\space\ \space\text{O\ U\ T\ P\ U\ T}}$ 🔽</th>
                    </tr>
<!-- GIT row -->    <tr><td align="left" valign="top"><!-- 🔵GITHUB OUTPUT BELOW (BLANK LINE BELOW)🔵 -->


```c
#include <stdio.h>

int main() {
    printf("Hello World");
    return 0;
}
```
</td></tr><!-- 🔵GITHUB OUTPUT END (BLANK LINE ABOVE)🔵 -->
<!-- CAPTION -->    <tr><th align="left"><sup>
<!-- CAPTION TEXT -->Table 13.5 &mdash; Syntax highlighting in Markdown
</table>                             <!-- 🟥🟩🟦TABLE END  🔼🔼(BLANK LINE BELOW) -->

To activate syntax highlighting, simply follow the first three backticks with the lowercase code for the language being used, the  `c` in this case:

If the code were JavaScript, the three backticks would be followed by `java` for example (` ```java `).

There is no space between the backticks and the language code.

**[:arrow_up: Top](#idtop)**<!-- END OF SECTION - LINK TO TOP🔽🔽(BLANK LINE ABOVE) -->
<HR>                        <!-- END OF SECTION - SEPARATING LINE                    -->
<br>                        <!-- END OF SECTION - PADDING    🔼🔼(BLANK LINE BELOW) -->

### 13.3.1<!--  🟥H3🟥--><img width="071" height="1" src="https://psop.uk/wi-s" alt="Spacer">Supported languages

GitHub supports syntax highlighting for many programming languages, the following lists them all and the language code that must follow the three backticks:

<table name="t-cc-nn" align="center"><!-- TABLE START🔽🔽(BLANK LINE ABOVE) -->
<!-- Header row --> <tr>
                        <th width="200" align="left">Language</th>
                        <th width="200" align="left">LanguageCode</th>
                        <th width="200" align="left">Language</th>
                        <th width="200" align="left">LanguageCode</th>
                    </tr>
<!-- Data row -->   <tr>
                        <td align="left">1C</td>
                        <td align="left"><code>1c</code></td>
                        <td align="left">Coq</td>
                        <td align="left"><code>coq</code></td>
                    </tr>
<!-- CAPTION -->    <tr><th colspan="3" align="left"><sup>
<!-- CAPTION TEXT -->   Table 13.6 &mdash; Supported languages for syntax highlighting
                    </sup></th></tr>
</table>
<br clear="all">                     <!-- TABLE END🔼🔼(BLANK LINE BELOW) -->

| Language | Language Code | Language | Language Code | Language |Language Code |
| --- | --- | --- | --- | --- |--- |
| 1C | `1c` | Grammatical Framework | `gf` |PowerShell | <sup>`powershell, ps, ps1` </sup> |
| 4D | `4d` | Golo | `golo, gololang` |Processing | `processing` |
| ABAP | `sap-abap, abap` | Gradle | `gradle` |Prolog | `prolog` |
| ABNF | `abnf` | GraphQL | `graphql, gql` |Properties | `properties` |
| Access logs | `accesslog` | Groovy | `groovy` |Protocol Buffers | `proto, protobuf` |
| Ada | `ada` | GSQL | `gsql` |Puppet | `puppet, pp` |
| Apex | `apex` | HTML, XML | `xml, html, xhtml, rss, a` |Python | `python, py, gyp` |
| Arduino | `arduino, ino` | HTTP | `http, https` |Python profiler results | `profile` |
| ARM assembler | `armasm, arm` | Haml | `haml` |Python REPL | `python-repl, pycon` |
| AVR assembler | `avrasm` | Handlebars | `handlebars, hbs, html.hb` |Q# | `qsharp` |
| ActionScript | `actionscript, as` | Haskell | `haskell, hs` |Q | `k, kdb` |
| Alan IF | `alan, i` | Haxe | `haxe, hx` |QML | `qml` |
| Alan | `ln` | High-level shader language | `hlsl` |R | `r` |
| AngelScript | `angelscript, asc` | Hy | `hy, hylang` |Raku | `raku, perl6, p6, pm6, ra` |
| Apache | `apache, apacheconf` | Ini, TOML | `ini, toml` |RakuDoc | `pod6, rakudoc` |
| AppleScript | `applescript, osascript` | Inform7 | `inform7, i7` |RakuQuoting | `rakuquoting` |
| Arcade | `arcade` | IRPF90 | `irpf90` |RakuRegexe | `rakuregexe` |
| AsciiDoc | `asciidoc, adoc` | Iptables | `iptables` |Razor CSHTML | `cshtml, razor, razor-csh` |
| AspectJ | `aspectj` | JSON | `json, jsonc` |ReasonML | `reasonml, re` |
| AutoHotkey | `autohotkey` | JSONata | `jsonata` |Rebol & Red | `redbol, rebol, red, red-` |
| AutoIt | `autoit` | Java | `java, jsp` |RenderMan RIB | `rib` |
| Awk | `awk, mawk, nawk, gawk` | JavaScript | `javascript, js, jsx` |RenderMan RSL | `rsl` |
| Ballerina | `ballerina, bal` | Jolie | `jolie, iol, ol` |ReScript | `rescript, res` |
| Bash | `bash, sh, zsh` | Julia | `julia, jl` |RiScript | `risc, riscript` |
| Basic | `basic` | Julia REPL | `julia-repl` |RISC-V Assembly | `riscv, riscvasm` |
| BBCode | `bbcode` | Kotlin | `kotlin, kt` |Roboconf | `graph, instances` |
| Blade (Laravel) | `blade` | Lang | `lang` |Robot Framework | `robot, rf` |
| BNF | `bnf` | LaTeX | `tex` |RPM spec files | `rpm-specfile, rpm, spec,` |
| BQN | `bqn` | Leaf | `leaf` |Ruby | `ruby, rb, gemspec, podsp` |
| Brainfuck | `brainfuck, bf` | Lean | `lean` |Rust | `rust, rs` |
| C# | `csharp, cs` | Lasso | `lasso, ls, lassoscript` |RVT Script | `rvt, rvt-script` |
| C | `c, h` | Less | `less` |SAS | `SAS, sas` |
| C++ | `cpp, hpp, cc, hh, c++, h` | LDIF | `ldif` |SCSS | `scss` |
| C/AL | `cal` | Liquid | `liquid` |SQL | `sql` |
| C3 | `c3` | Lisp | `lisp` |STEP Part 21 | `p21, step, stp` |
| Cache Object Script | `cos, cls` | LiveCode Server | `livecodeserver` |Scala | `scala` |
| Candid | `candid, did` | LiveScript | `livescript, ls` |Scheme | `scheme` |
| CMake | `cmake, cmake.in` | LookML | `lookml` |Scilab | `scilab, sci` |
| COBOL | `cobol, standard-cobol` | Lua | `lua, pluto` |SFZ | `sfz` |
| CODEOWNERS | `codeowners` | Luau | `luau` |Shape Expressions | `shexc` |
| Coq | `coq` | Macaulay2 | `macaulay2` |Shell | `shell, console` |
| CSP | `csp` | Makefile | `makefile, mk, mak, make` |Smali | `smali` |
| CSS | `css` | Markdown | `markdown, md, mkdown, mk` |Smalltalk | `smalltalk, st` |
| Cap’n Proto | `capnproto, capnp` | Mathematica | `mathematica, mma, wl` |SML | `sml, ml` |
| Chaos | `chaos, kaos` | Matl+C86:D134ab | `matlab` |Solidity | `solidity, sol` |
| Chapel | `chapel, chpl` | Maxima | `maxima` |Splunk SPL | `spl` |
| Cisco CLI | `cisco` | Maya Embedded Language | `mel` |Stan | `stan, stanfuncs` |
| Clojure | `clojure, clj` | Mercury | `mercury` |Stata | `stata` |
| CoffeeScript | `coffeescript, coffee, cs` | MetaPost | `metapost` |Structured Text | `iecst, scl, stl, structu` |
| CpcdosC+ | `cpc` | MIPS Assembler | `mips, mipsasm` |Stylus | `stylus, styl` |
| Crmsh | `crmsh, crm, pcmk` | Mint | `mint` |SubUnit | `subunit` |
| Crystal | `crystal, cr` | Mirth | `mirth` |Supercollider | `supercollider, sc` |
| cURL | `curl` | mIRC Scripting Language | `mirc, mrc` |Svelte | `svelte` |
| Cypher (Neo4j) | `cypher` | Mizar | `mizar` |Swift | `swift` |
| D | `d` | MKB | `mkb` |Tcl | `tcl, tk` |
| Dafny | `dafny` | MLIR | `mlir` |Terraform (HCL) | `terraform, tf, hcl` |
| Dart | `dart` | Mojolicious | `mojolicious` |Test Anything Protocol | `tap` |
| Delphi | `dpr, dfm, pas, pascal` | Monkey | `monkey` |Thrift | `thrift` |
| Diff | `diff, patch` | Moonscript | `moonscript, moon` |Toit | `toit` |
| Django | `django, jinja` | Motoko | `motoko, mo` |TP | `tp` |
| DNS Zone file | `dns, zone, bind` | N1QL | `n1ql` |Transact-SQL | `tsql` |
| Dockerfile | `dockerfile, docker` | NSIS | `nsis` |TTCN-3 | `ttcn, ttcnpp, ttcn3` |
| DOS | `dos, bat, cmd` | Never | `never` |Twig | `twig, craftcms` |
| dsconfig | `dsconfig` | Nginx | `nginx, nginxconf` |TypeScript | `typescript, ts, tsx, mts` |
| DTS (Device Tree) | `dts` | Nim | `nim, nimrod` |Unicorn Rails log | `unicorn-rails-log` |
| Dust | `dust, dst` | Nix | `nix` |Unison | `unison, u` |
| Dylan | `dylan` | Oak | `oak` |VB.Net | `vbnet, vb` |
| EBNF | `ebnf` | Object Constraint Language | `ocl` |VBA | `vba` |
| Elixir | `elixir` | OCaml | `ocaml, ml` |VBScript | `vbscript, vbs` |
| Elm | `elm` | Objective C | `objectivec, objc, ob` |VHDL | `vhdl` |
| Erlang | `erlang, erl` | Odin | `odin` |Vala | `vala` |
| Excel | `excel, xls, xlsx` | OpenGL Shading Language | `glsl` |Verilog | `verilog, v` |
| Extempore | `extempore, xtlang, xtm` | OpenSCAD | `openscad, scad` |Vim Script | `vim` |
| F# | `fsharp, fs, fsx, fsi, fs` | Oracle Rules Language | `ruleslanguage` |WGSL | `wgsl` |
| FIX | `fix` | Oxygene | `oxygene` |X# | `xsharp, xs, prg` |
| Flix | `flix` | PF | `pf, pf.conf` |X++ | `axapta, x++` |
| Fortran | `fortran, f90, f95` | PHP | `php` |x86 Assembly | `x86asm` |
| FunC | `func` | Papyrus | `papyrus, psc` |x86 Assembly (AT&T) | `x86asmatt` |
| G-Code | `gcode, nc` | Parser3 | `parser3` |XL | `xl, tao` |
| Gams | `gams, gms` | Perl | `perl, pl, pm` |XQuery | `xquery, xpath, xq, xqm` |
| GAUSS | `gauss, gss` | Phix | `phix` |YAML | `yml, yaml` |
| GDScript | `godot, gdscript` | Pine Script | `pine, pinescript` |ZenScript | `zenscript, zs` |
| Gherkin | `gherkin` | Plaintext | `plaintext, txt, text` |Zephir | `zephir, zep` |
| Glimmer and EmberJS | `hbs, glimmer, html.hbs,` | Pony | `pony` |Zig | `zig` |
| GN for Ninja | `gn, gni` | PostgreSQL & PL/pgSQL | `pgsql, postgre` | | `` |
| Go | `go, golang` | PowerOn | `poweron, po` | | `` |







<hr><!-- FOOTNOTE SEPARATOR 🟡🟡🟡🟡🟡 -->
<a name="idfn" href="#idfn">Footnotes:<!-- 🟡FOOTNOTE TITLE🟡 -->&emsp;&emsp;&emsp;&emsp;&emsp;</a>
<br><br><br>

> [!NOTE]<!-- 🟡FOOTNOTE CONTENT -->
> <a name="fn-01" href="#rn-01"><sup>💠1</sup></a>&emsp;<!-- FOOTNOTE CONTENT TEXT -->Syntax highlighting is the colouring of various commands, attributes, variables &c. within a code fragment to highlight different components of the code. It is done to make the code more readable.<!--  CONTENT TEXT END --><a href="#rn-01">↩</a><!-- 🟡🟡🟡🟡🟡 FOOTNOTE END -->











<br><br>            <!-- END OF PAGE - 🟥🟥🟥🟥🟥 PADDING🔽🔽(NO BLANK LINE ABOVE) -->
<hr>                <!-- END OF PAGE - 🟥🟥🟥🟥🟥 SEPARATING LINE                   -->
<a name="idend"></a><!-- END OF PAGE – 🟥🟥🟥🟥🟥 MARKER 🔼🔼                      -->