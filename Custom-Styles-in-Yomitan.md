You can change the appearance of Jitendex in Yomitan by adding custom styles. This page contains some examples.

To add custom styles to Yomitan, open the extension's settings page. 



<table>
  <tr>
     <td>Scroll down to the "Popup Appearance" section and click the "Configure custom CSS..." button.</td>
     <td><img alt='Screenshot of the "Configure custom CSS..." button in the Yomitan settings page' src='https://github.com/stephenmk/Jitendex/assets/8003332/d3013057-2324-4b49-a9e2-00f9b20f7cb7'/></td>
  </tr>
  <tr>
     <td>Paste the custom style text into the "Popup CSS" textbox.</td>
     <td><img alt='Screenshot of the CSS textbox' src='https://github.com/stephenmk/Jitendex/assets/8003332/4dbf13c2-62ec-4922-9e45-f24a02fd16e9'/></td>
  </tr>
</table>

# Hiding Example Sentences

If for some reason you do not want to see the example sentences, you can easily hide them with CSS.

```css
/* Hide Japanese example sentences in Jitendex and their English translations */
li[data-sc-content|="example-sentence"] {
  display: none;
}
```

Alternatively, you may also keep the Japanese example sentences visible and only hide their English translations.

```css
/* Hide only the English translations of the example sentences in Jitendex */
li[data-sc-content="example-sentence-b"] {
  display: none;
}
```

# Highlighting the Example Keyword

Example sentences within an entry for a word will naturally contain a usage of that word. By default, this usage is highlighted with a red wavy line. This highlight serves two purposes.

1. It allows the reader to easily locate the word within the sentence and to examine its surrounding context.
2. Sometimes the same word is used more than once within a sentence and with different meanings. In these cases, only the usage of the word with the relevant meaning is highlighted.

<table>
  <tr>
     <td>Some users do not like the red wavy line because it reminds them<br>of the spelling error markings used in word processing software.</td>
     <td><img alt='Screenshot of the red wavy keyword highlight' src='https://github.com/stephenmk/Jitendex/assets/8003332/4f9f8afd-8cd7-4e0c-ba6a-d64b88bbe5cf' width='500'/></td>
  </tr>
  <tr>
     <td>

```css
/* Highlight example keywords using Bold and Underline */
span[data-sc-content="example-keyword"] {
  font-weight: bold !important;
  text-decoration: underline !important;
}
```
    
</td>
     <td><img alt='Screenshot of the bold and underlined keyword highlight' src='https://github.com/stephenmk/Jitendex/assets/8003332/f9c68429-0f26-4031-ba9f-cb216285af3f' width='500'/></td>
  </tr>
</table>