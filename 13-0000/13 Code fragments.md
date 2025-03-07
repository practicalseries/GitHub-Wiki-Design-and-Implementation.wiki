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
| 1C | `1c` | Grammatical Framework | `gf` |PowerShell | `powershell, ps, ps1` |
| 4D | `4d` |CSP | `csp` |
| ABAP | `sap-abap, abap` |CSS | `css` |
| ABNF | `abnf` |Cap’n Proto | `capnproto, capnp` |
| Access logs | `accesslog` |Chaos | `chaos, kaos` |
| Ada | `ada` |Chapel | `chapel, chpl` |
| Apex | `apex` |Cisco CLI | `cisco` |
| Arduino | `arduino, ino` |Clojure | `clojure, clj` |
| ARM assembler | `armasm, arm` |CoffeeScript | `coffeescript, coffee, cs` |
| AVR assembler | `avrasm` |CpcdosC+ | `cpc` |
| ActionScript | `actionscript, as` |Crmsh | `crmsh, crm, pcmk` |
| Alan IF | `alan, i` |Crystal | `crystal, cr` |
| Alan | `ln` |cURL | `curl` |
| AngelScript | `angelscript, asc` |Cypher (Neo4j) | `cypher` |
| Apache | `apache, apacheconf` |D | `d` |
| AppleScript | `applescript, osascript` |Dafny | `dafny` |
| Arcade | `arcade` |Dart | `dart` |
| AsciiDoc | `asciidoc, adoc` |Delphi | `dpr, dfm, pas, pascal` |
| AspectJ | `aspectj` |Diff | `diff, patch` |
| AutoHotkey | `autohotkey` |Django | `django, jinja` |
| AutoIt | `autoit` |DNS Zone file | `dns, zone, bind` |
| Awk | `awk, mawk, nawk, gawk` |Dockerfile | `dockerfile, docker` |
| Ballerina | `ballerina, bal` |DOS | `dos, bat, cmd` |
| Bash | `bash, sh, zsh` |dsconfig | `dsconfig` |
| Basic | `basic` |DTS (Device Tree) | `dts` |
| BBCode | `bbcode` |Dust | `dust, dst` |
| Blade (Laravel) | `blade` |Dylan | `dylan` |
| BNF | `bnf` |EBNF | `ebnf` |
| BQN | `bqn` |Elixir | `elixir` |
| Brainfuck | `brainfuck, bf` |Elm | `elm` |
| C# | `csharp, cs` |Erlang | `erlang, erl` |
| C | `c, h` |Excel | `excel, xls, xlsx` |
| C++ | `cpp, hpp, cc, hh, c++, h` |Extempore | `extempore, xtlang, xtm` |
| C/AL | `cal` |F# | `fsharp, fs, fsx, fsi, fs` |
| C3 | `c3` |FIX | `fix` |
| Cache Object Script | `cos, cls` |Flix | `flix` |
| Candid | `candid, did` |Fortran | `fortran, f90, f95` |
| CMake | `cmake, cmake.in` |FunC | `func` |
| COBOL | `cobol, standard-cobol` |G-Code | `gcode, nc` |
| CODEOWNERS | `codeowners` |Gams | `gams, gms` |
| Coq | `coq` |GAUSS | `gauss, gss` |
| CSP | `csp` |GDScript | `godot, gdscript` |
| CSS | `css` |Gherkin | `gherkin` |
| Cap’n Proto | `capnproto, capnp` |Glimmer and EmberJS | `hbs, glimmer, html.hbs,` |
| Chaos | `chaos, kaos` |GN for Ninja | `gn, gni` |
| Chapel | `chapel, chpl` |Go | `go, golang` |
| Cisco CLI | `cisco` | | `` |
| Clojure | `clojure, clj` | | `` |
| CoffeeScript | `coffeescript, coffee, cs` | | `` |
| CpcdosC+ | `cpc` | | `` |
| Crmsh | `crmsh, crm, pcmk` | | `` |
| Crystal | `crystal, cr` | | `` |
| cURL | `curl` | | `` |
| Cypher (Neo4j) | `cypher` | | `` |
| D | `d` | | `` |
| Dafny | `dafny` | | `` |
| Dart | `dart` | | `` |
| Delphi | `dpr, dfm, pas, pascal` | | `` |
| Diff | `diff, patch` | | `` |
| Django | `django, jinja` | | `` |
| DNS Zone file | `dns, zone, bind` | | `` |
| Dockerfile | `dockerfile, docker` | | `` |
| DOS | `dos, bat, cmd` | | `` |
| dsconfig | `dsconfig` | | `` |
| DTS (Device Tree) | `dts` | | `` |
| Dust | `dust, dst` | | `` |
| Dylan | `dylan` | | `` |
| EBNF | `ebnf` | | `` |
| Elixir | `elixir` | | `` |
| Elm | `elm` | | `` |
| Erlang | `erlang, erl` | | `` |
| Excel | `excel, xls, xlsx` | | `` |
| Extempore | `extempore, xtlang, xtm` | | `` |
| F# | `fsharp, fs, fsx, fsi, fs` | | `` |
| FIX | `fix` | | `` |
| Flix | `flix` | | `` |
| Fortran | `fortran, f90, f95` | | `` |
| FunC | `func` | | `` |
| G-Code | `gcode, nc` | | `` |
| Gams | `gams, gms` | | `` |
| GAUSS | `gauss, gss` | | `` |
| GDScript | `godot, gdscript` | | `` |
| Gherkin | `gherkin` | | `` |
| Glimmer and EmberJS | `hbs, glimmer, html.hbs,` | | `` |
| GN for Ninja | `gn, gni` | | `` |
| Go | `go, golang` | | `` |







<hr><!-- FOOTNOTE SEPARATOR 🟡🟡🟡🟡🟡 -->
<a name="idfn" href="#idfn">Footnotes:<!-- 🟡FOOTNOTE TITLE🟡 -->&emsp;&emsp;&emsp;&emsp;&emsp;</a>
<br><br><br>

> [!NOTE]<!-- 🟡FOOTNOTE CONTENT -->
> <a name="fn-01" href="#rn-01"><sup>💠1</sup></a>&emsp;<!-- FOOTNOTE CONTENT TEXT -->Syntax highlighting is the colouring of various commands, attributes, variables &c. within a code fragment to highlight different components of the code. It is done to make the code more readable.<!--  CONTENT TEXT END --><a href="#rn-01">↩</a><!-- 🟡🟡🟡🟡🟡 FOOTNOTE END -->











<br><br>            <!-- END OF PAGE - 🟥🟥🟥🟥🟥 PADDING🔽🔽(NO BLANK LINE ABOVE) -->
<hr>                <!-- END OF PAGE - 🟥🟥🟥🟥🟥 SEPARATING LINE                   -->
<a name="idend"></a><!-- END OF PAGE – 🟥🟥🟥🟥🟥 MARKER 🔼🔼                      -->