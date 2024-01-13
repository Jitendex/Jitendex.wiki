The appearance of Jitendex in Yomitan can be changed by adding custom styles. This page contains some examples.

To add custom styles to Yomitan, open the extension's settings page. 

<table>
  <tr>
     <td>Scroll down to the "Popup Appearance" section and click the "Configure custom CSS..." button.</td>
     <td><img alt='Screenshot of the "Configure custom CSS..." button in the Yomitan settings page'src='https://github.com/stephenmk/Jitendex/assets/8003332/d3013057-2324-4b49-a9e2-00f9b20f7cb7'/></td>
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