<a name="idtop"></a><!-- 🟢TOP OF PAGE - MARKER  (BLANK LINE BELOW)   -->

<img width="896px" src="./ps-github-wiki-logo.svg" alt="PAL Logo showing Wiki Documentation heading"><!-- 🟢TOP OF PAGE - LOGO IMAGE -->
<p align="right"><img height="18" src="https://img.shields.io/badge/Web_ID-0700--eaE-blue"></p>      <!-- 🟢TOP OF PAGE - WEB ID     --> 

# 7<!--         🟥H1🟥--><img width="101" height="1" src="https://psop.uk/wi-s" alt="Spacer">Special characters and escaping characters

GitHub uses the Segoe UI font *(pronounced seg-o-ee)* as standard across all its Wiki pages (at least it does on Windows based browsers). Segoe is a large font with a very great number of characters all of which can be accessed by using escape codes.

*“Escaping”* a character is a term that applies to special characters that would otherwise be used to format the text in some way *(asterisks for example)*, it allows the character to be displayed as a character rather than being interpreted as a formatting instruction.

This *“escaping”* process takes different forms for different languages (Markdown, HTML &c.), but always results in the true character being rendered.

This escaping process allows the full range of the Segoe UI font characters to be accessed (not just the ones that can be entered from a keyboard). Thing like this:

&emsp;&emsp;&emsp;▛ ▜ ♑ ♞ ♬

There is a spreadsheet with the full Segoe UI character set <a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/C-0000/04-data/segou_full_character_set.xlsx" title="Use ctrl+click to open file in new tab">here</a>:

It’s a big list, there are 40,000 characters in it (not all of which render on GitHub, *but 26,684 of them do)*.

These are also listed in <a href="pagennn#idxxx">Appendix&nbsp;C</a> of this Wiki.

## 7.1<!--      🟥H2🟥--><img width="091" height="1" src="https://psop.uk/wi-s" alt="Spacer">Escape characters and character codes

Markdown has a mechanism for displaying characters that would otherwise be use to format text *(asterisks for example)*, this mechanism is called *“escaping the character”*. It is also possible to use a Unicode value to display a specific character (in either decimal or hexadecimal format), plus all the HTML symbol codes (the ones that begin with an ampersand) are also supported.

### 7.1.1<!--   🟥H3🟥--><img width="083" height="1" src="https://psop.uk/wi-s" alt="Spacer">Heading_level_3

With Markdown, to display a literal character (i.e. to make the character appear in the text rather than format the text), precede it with a backslash character `\`.

For example if the following Markdown text were used:

<table name="t-07-00a" align="center"><!-- 🔴🟢🔵TABLE START🔽🔽(BLANK LINE ABOVE) -->
<!-- TOP & WIDTH --><tr><th width="850" align="right"><sup>Markdown and GitHub output
                    </sup></th></tr>
<!-- Header row --> <tr>
                        <th align="left">${\large \color{#0050C0}\text{M\ A\ R\ K\ D\ O\ W\ N}}$ 🔽</th>
                    </tr>
<!-- MD row -->     <tr><td align="left"><br><!-- 🔴MARKDOWN BELOW🔴 -->

```md
* Without a backslash this is rendered as a list.
```
<p> </p></td></tr><!-- 🔴MARKDOWN END OF ROW🔴 -->
<!-- Header row --> <tr>
                        <th align="left">${\large \color{#B00000}\text{G\ I\ T\ H\ U\ B}\space\ \space\text{O\ U\ T\ P\ U\ T}}$ 🔽</th>
                    </tr>
<!-- GIT row -->    <tr><td align="left" valign="top"><!-- 🔵GITHUB OUTPUT BELOW (BLANK LINE BELOW)🔵 -->

* Without a backslash this is rendered as a list.

</td></tr><!-- 🔵GITHUB OUTPUT END (BLANK LINE ABOVE)🔵 -->
</table>                             <!-- 🟥🟩🟦TABLE END  🔼🔼(BLANK LINE BELOW) -->

<a href="pagennn#idxxx">Section&nbsp;8</a> explains about lists. The point here is that if we wish to display the asterisk as an asterisk, we need to escape it *(by adding a backslash)*:

<table name="t-07-00b" align="center"><!-- 🔴🟢🔵TABLE START🔽🔽(BLANK LINE ABOVE) -->
<!-- TOP & WIDTH --><tr><th width="850" align="right"><sup>Markdown and GitHub output
                    </sup></th></tr>
<!-- Header row --> <tr>
                        <th align="left">${\large \color{#0050C0}\text{M\ A\ R\ K\ D\ O\ W\ N}}$ 🔽</th>
                    </tr>
<!-- MD row -->     <tr><td align="left"><br><!-- 🔴MARKDOWN BELOW🔴 -->

```md
\* With a backslash it renders as an asterisk.
```
<p> </p></td></tr><!-- 🔴MARKDOWN END OF ROW🔴 -->
<!-- Header row --> <tr>
                        <th align="left">${\large \color{#B00000}\text{G\ I\ T\ H\ U\ B}\space\ \space\text{O\ U\ T\ P\ U\ T}}$ 🔽</th>
                    </tr>
<!-- GIT row -->    <tr><td align="left" valign="top"><!-- 🔵GITHUB OUTPUT BELOW (BLANK LINE BELOW)🔵 -->

\* With a backslash it renders as an asterisk.

</td></tr><!-- 🔵GITHUB OUTPUT END (BLANK LINE ABOVE)🔵 -->
</table>                             <!-- 🟥🟩🟦TABLE END  🔼🔼(BLANK LINE BELOW) -->

The following characters can all be *“escaped”* by placing a backslash before the character:

<table name="t-07-01" align="center"><!-- TABLE START🔽🔽(BLANK LINE ABOVE) -->
<!-- Header row -->     <tr>
                            <th width="100" align="center">Character</th>
                            <th width="400" align="left">Name</th>
                            <th width="150" align="center">Escape symbol</th>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>\</p></td>
                            <td align="left"><p>Backslash</p></td>
                            <td align="center"><p><code>\\</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>`</p></td>
                            <td align="left"><p>Backtick</p></td>
                            <td align="center"><p><code>\`</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>*</p></td>
                            <td align="left"><p>Asterisk</p></td>
                            <td align="center"><p><code>\*</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>_</p></td>
                            <td align="left"><p>Underscore</p></td>
                            <td align="center"><p><code>\_</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>{&emsp;}</p></td>
                            <td align="left"><p>Braces</p></td>
                            <td align="center"><p><code>\{</code>&emsp;<code>\}</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>[&emsp;]</p></td>
                            <td align="left"><p>Brackets</p></td>
                            <td align="center"><p><code>\[</code>&emsp;<code>\]</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>&lt;&emsp;&gt;</p></td>
                            <td align="left"><p>Angle brackets</p></td>
                            <td align="center"><p><code>\&lt;</code>&emsp;<code>\&gt;</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>(&emsp;)</p></td>
                            <td align="left"><p>Parentheses</p></td>
                            <td align="center"><p><code>\(</code>&emsp;<code>\)</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>#</p></td>
                            <td align="left"><p>Hash sign</p></td>
                            <td align="center"><p><code>\#</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>+</p></td>
                            <td align="left"><p>Plus sign</p></td>
                            <td align="center"><p><code>\+</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>-</p></td>
                            <td align="left"><p>Minus sign (hyphen)</p></td>
                            <td align="center"><p><code>\-</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>.</p></td>
                            <td align="left"><p>Full stop</p></td>
                            <td align="center"><p><code>\.</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>!</p></td>
                            <td align="left"><p>Exclamation mark</p></td>
                            <td align="center"><p><code>\!</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="center"><p>|</p></td>
                            <td align="left"><p>Pipe</p></td>
                            <td align="center"><p><code>\|</code></p></td>
                        </tr>
<!-- CAPTION -->    <tr><th colspan="3" align="left"><sup>
<!-- CAPTION TEXT -->Table 7.1 &mdash; Markdown escapable characters 
                     </sup></th></tr>
</table>                             <!-- TABLE END  🔼🔼(BLANK LINE BELOW) -->

**[:arrow_up: Top](#idtop)**<!-- END OF SECTION - LINK TO TOP🔽🔽(BLANK LINE ABOVE) -->
<HR>                        <!-- END OF SECTION - SEPARATING LINE                    -->
<br>                        <!-- END OF SECTION - PADDING    🔼🔼(BLANK LINE BELOW) -->

### 7.1.2<!--   🟥H3🟥--><img width="080" height="1" src="https://psop.uk/wi-s" alt="Spacer">HTML escape sequences

Like Markdown, HTML has reserved characters, mostly the less than `<` and greater than signs `>`. These can also be escaped in HTML by using escape sequences.

There are several of these reserved characters in HTML:

<table name="t-07-02" align="center"><!-- TABLE START🔽🔽(BLANK LINE ABOVE) -->
<!-- Data row -->       <tr>
                            <td align="left"><p>Less than 	</p></td>
                            <td align="left"><p>&lt;</p></td>
                            <td align="left"><p>Replacement code:</p></td>
                            <td align="left"><p><code>&amp;lt;</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="left"><p>Greater than </p></td>
                            <td align="left"><p>&gt;</p></td>
                            <td align="left"><p>Replacement code:</p></td>
                            <td align="left"><p><code>&amp;gt;</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="left"><p>Ampersand </p></td>
                            <td align="left"><p>&amp;</p></td>
                            <td align="left"><p>Replacement code:</p></td>
                            <td align="left"><p><code>&amp;amp;</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="left"><p>Double quotation mark</p></td>
                            <td align="left"><p>&quot;</p></td>
                            <td align="left"><p>Replacement code:</p></td>
                            <td align="left"><p><code>&amp;quot;</code></p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="left"><p>Single quotation mark</p></td>
                            <td align="left"><p>&apos;</p></td>
                            <td align="left"><p>Replacement code:</p></td>
                            <td align="left"><p><code>&amp;apos;</code></p></td>
                        </tr>
<!-- CAPTION -->    <tr><th colspan="4" align="left"><sup>
<!-- CAPTION TEXT -->Table 7.2 &mdash; HTML reserved characters and escape sequences 
                     </sup></th></tr>
</table>                             <!-- TABLE END  🔼🔼(BLANK LINE BELOW) -->

HTML provides a series of escape sequences *(sometimes called symbol codes)* that start with an ampersand `&` followed by a meaningful group of characters *(well, meaningful in a way, some require a degree of interpretation)* and ending with a semicolon `;`. For example, the escape sequence for a less than symbol `<` is `&lt;`. 

Escape sequences always start with the ampersand character `&` and end with a semicolon `;`.

Basically, HTML escape sequences are a group of characters that are translated by the browser into a specific symbol.

Whenever the browser comes across the sequence of characters `&lt;`, it will display a less than sign `<`.

There are many other HTML escape sequences for characters not accessible via the key board `&mu;` for example displays the Greek Mu character µ. <a href="pagennn#idxxx">Appendix&nbsp;A.1</a> contains a full list of all HTML escape sequences.

**All of these HTML escape sequences work in Markdown, just put them in the text and GitHub will display them correctly.**

**[:arrow_up: Top](#idtop)**<!-- END OF SECTION - LINK TO TOP🔽🔽(BLANK LINE ABOVE) -->
<HR>                        <!-- END OF SECTION - SEPARATING LINE                    -->
<br>                        <!-- END OF SECTION - PADDING    🔼🔼(BLANK LINE BELOW) -->

### 7.1.3<!--   🟥H3🟥--><img width="080" height="1" src="https://psop.uk/wi-s" alt="Spacer">HTML decimal and hexadecimal escape codes

The escape sequences of the previous section are one way of displaying reserved and non-keyboard characters. These escape sequences are intended to be intuitive mnemonics for the symbols they represent *(that said, I usually have to look them up)*. The problem is that not every character has one.

It is possible to use the Unicode value of the character as an *“escape code”* (as opposed to an escape sequence).

Every character that can be displayed has a Unicode value (a number), specifically a value given using the Unicode transformation format-8 (UTF-8<a name="rn-01" href="#fn-01"><!-- 🟨FOOTNOTE LINK🟨--><sup>💠1</sup></a>). For example, the letter “A” has a Unicode value of `65`, “B” `66` &c., there is a full list on Wikipedia: https://en.wikipedia.org/wiki/List_of_Unicode_characters. <a href="pagennn#idxxx">Appendix&nbsp;C</a> contains a spreadsheet with the full character set.

In HTML and GitHub Flavoured Markdown, any character can be entered by using its Unicode value as an escape code. HTML escape codes are preceded by the ampersand and hash characters `&#` and finished with a semicolon `;`.



<hr><!-- FOOTNOTE SEPARATOR 🟡🟡🟡🟡🟡 -->
<a name="idfn" href="#idfn">Footnotes:<!-- 🟡FOOTNOTE TITLE🟡 -->&emsp;&emsp;&emsp;&emsp;&emsp;</a>
<br><br><br>

> [!NOTE]<!-- 🟡FOOTNOTE CONTENT -->
> <a name="fn-01" href="#rn-01"><sup>💠1</sup></a>&emsp;<!-- FOOTNOTE CONTENT TEXT -->UTF-8 is a Unicode character set that is backwards compatible with the old 7-bit ASCII char-acters that those of us of a certain age will remember. The 8 means it uses 8-bit blocks (bytes to most people, but octets in the Unicode standard) to represent characters, it can have up to 4 bytes and can represent all Unicode characters *(there is a lot of them, ‘bout a million)*.<!--  CONTENT TEXT END --><a href="#rn-01">↩</a>
>
> UTF-8 is the standard character set for web pages and E-mail.


<br><br>            <!-- END OF PAGE - 🟥🟥🟥🟥🟥 PADDING🔽🔽(NO BLANK LINE ABOVE) -->
<hr>                <!-- END OF PAGE - 🟥🟥🟥🟥🟥 SEPARATING LINE                   -->
<a name="idend"></a><!-- END OF PAGE – 🟥🟥🟥🟥🟥 MARKER 🔼🔼                      -->