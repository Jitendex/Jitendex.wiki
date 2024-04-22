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
[data-sc-content|="example-sentence"] {
  display: none;
}
```

# Hiding Database Links

<table>
  <tr>
     <td width="50%">Hyperlinks to the online database records for a given Jitendex entry are included at the bottom of every entry.<br><br>They can be hidden with CSS if you do not want to see them.<br><br>


```css
/* Hide source database links in Jitendex */
[data-sc-content|="attribution"] {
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


