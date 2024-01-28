You can change the appearance of Jitendex in Yomitan by adding custom styles. This page contains some examples.

To add custom styles to Yomitan, open the extension's settings page. 



<table>
  <tr>
     <td width="50%">Scroll down to the "Popup Appearance" section and click the "Configure custom CSS..." button.</td>
     <td><img alt='Screenshot of the "Configure custom CSS..." button in the Yomitan settings page' src='https://github.com/stephenmk/Jitendex/assets/8003332/8c55719c-95af-4afa-8193-ad1950ccada4'/></td>
  </tr>
  <tr>
     <td>Paste the custom style text into the "Popup CSS" textbox.</td>
     <td><img alt='Screenshot of the CSS textbox' src='https://github.com/stephenmk/Jitendex/assets/8003332/20703eea-63cf-4ba4-af4f-e3930f6a6899'/></td>
  </tr>
</table>

# Hiding Example Sentences

If for any reason you do not want to see the example sentences, you can easily hide them with CSS.

```css
/* Hide Japanese example sentences in Jitendex and their English translations */
li[data-sc-content|="example-sentence"] {
  display: none;
}
```

# Highlighting the Example Keyword

> [!NOTE]  
> As of 2024/01/22, this section is a little outdated. Future versions of Jitendex will use [red emphasis dots](https://github.com/stephenmk/Jitendex/issues/66#issuecomment-1912998748) to highlight example sentence keywords. In order to properly implement this feature, I need to wait for a [new version of Yomitan](https://github.com/themoeway/yomitan/pull/556) to be released. I will update this section with the finalized instructions after it is available.

Example sentences within an entry for a word will naturally contain a usage of that word. By default, this usage is highlighted with a red wavy line. This highlight serves two purposes.

1. It allows the reader to easily locate the word within the sentence and to examine its surrounding context.
2. Sometimes the same word is used more than once within a sentence and with different meanings. In these cases, only the usage of the word with the relevant meaning is highlighted.

<table>
  <tr>
     <td width="50%">Some users do not like the red wavy line because it reminds them of the spelling error markings used in word processing software.</td>
     <td><img alt='Screenshot of the red wavy keyword highlight' src='https://github.com/stephenmk/Jitendex/assets/8003332/d05e1ce1-9d09-4c3a-9dce-38c7e4489992'/></td>
  </tr>
  <tr>
     <td width="50%">

```css
/* Highlight example keywords using Bold and Underline */
span[data-sc-content="example-keyword"] {
  font-weight: bold !important;
  text-decoration: underline !important;
}
```
    
</td>
     <td><img alt='Screenshot of the bold and underlined keyword highlight' src='https://github.com/stephenmk/Jitendex/assets/8003332/f9c68429-0f26-4031-ba9f-cb216285af3f'/></td>
  </tr>
  <tr>
     <td width="50%">

```css
/* Highlight example keywords using color and shadow */
span[data-sc-content="example-keyword"] {
  color: darkorange !important;
  text-shadow: 0.5px 0.5px 0.5px black !important;
  text-decoration: none !important;
}
```
</td>
     <td><img alt='Screenshot of the orange keyword with text shadow' src='https://github.com/stephenmk/Jitendex/assets/8003332/866f7f13-a53d-40f4-810d-7fda494a6118'/></td>
  </tr>
</table>

# Hiding Database Links

<table>
  <tr>
     <td width="50%">Hyperlinks to the online database records for a given Jitendex entry are included at the bottom of every entry.<br><br>They can be hidden with CSS if you do not want to see them.<br><br>


```css
/* Hide source database links in Jitendex */
div[data-sc-content="attribution"] {
  display: none;
}
```
</td>
     <td><img alt='Screenshot of a the database hyperlinks at the bottom of a Jitendex entry' src='https://github.com/stephenmk/Jitendex/assets/8003332/3af2d869-8235-40bc-9883-7a8984bc3f6f'/></td>
  </tr>
</table>


# Hiding Lists of Forms

<table>
  <tr>
     <td width="50%">If you use Yomitan's "Group related terms" mode for grouping search results, then lists of forms will appear above an entry.<br><br>Jitendex also displays this information at the bottom of entries. The following CSS can be used to hide the bottom list.<br><br>

```css
/* Hide lists of forms in Jitendex */
[data-sc-content="forms"]:has(ul) {
  display: none;
}
```
</td>
     <td><img alt='Screenshot of the entry for コンピュータ in Jitendex which displays the list of forms twice' src='https://github.com/stephenmk/Jitendex/assets/8003332/54a9b8e9-7b02-4573-85e1-6a90963c8e5b'/></td>
  </tr>
</table>


