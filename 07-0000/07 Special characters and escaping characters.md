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
<!-- Header row -->     <tr>
                            <th colspan="4" align="center">html reserved characters</th>
                        </tr>
<!-- Data row -->       <tr>
                            <td colspan="4" align="center"><p>The following have special meaning in HTML:</p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="left"><p>Less than 	</p></td>
                            <td align="left"><p>&lt;</p></td>
                            <td align="left"><p>Replacement code:</p></td>
                            <td align="left"><p>&amp;lt;</p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="left"><p>Greater than </p></td>
                            <td align="left"><p>&gt;</p></td>
                            <td align="left"><p>Replacement code:</p></td>
                            <td align="left"><p>&amp;gt;</p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="left"><p>Ampersand </p></td>
                            <td align="left"><p>&amp;</p></td>
                            <td align="left"><p>Replacement code:</p></td>
                            <td align="left"><p>&amp;amp;</p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="left"><p>Double quotation mark</p></td>
                            <td align="left"><p>&quot;</p></td>
                            <td align="left"><p>Replacement code:</p></td>
                            <td align="left"><p>&amp;quot;</p></td>
                        </tr>
<!-- Data row -->       <tr>
                            <td align="left"><p>Single quotation mark</p></td>
                            <td align="left"><p>&apos;</p></td>
                            <td align="left"><p>Replacement code:</p></td>
                            <td align="left"><p>&amp;apos;</p></td>
                        </tr>
<!-- CAPTION -->    <tr><th colspan="3" align="left"><sup>
<!-- CAPTION TEXT -->Table 7.2 &mdash; HTML reserved characters and escape sequences 
                     </sup></th></tr>
</table>                             <!-- TABLE END  🔼🔼(BLANK LINE BELOW) -->






<br><br>            <!-- END OF PAGE - 🟥🟥🟥🟥🟥 PADDING🔽🔽(NO BLANK LINE ABOVE) -->
<hr>                <!-- END OF PAGE - 🟥🟥🟥🟥🟥 SEPARATING LINE                   -->
<a name="idend"></a><!-- END OF PAGE – 🟥🟥🟥🟥🟥 MARKER 🔼🔼                      -->