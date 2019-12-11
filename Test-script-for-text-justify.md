http://w3c.github.io/i18n-tests/css-text/interactive/int-text-justify-000.html


# Tamil


[1] By default, with text-align set to justify, the browser will justify the text in HTML and in a textarea
---
add the text below, and adjust the box width
தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

FF, Saf: no justification for the textarea

Ch ok


[2] When large gaps appear between words the browser will automatically expand/contract the inter-character spacing to reduce the size of the gaps. 
---
add the text below, and adjust the box width
தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

FF, Chr, Saf: no 


 
[3] When a narrow column means that only one word fits on a line, the word will be stretched to fit the whole width of the column.
---
add the text below, and adjust the box width so that the word ஒவ்வொருவருக்கும் appears alone on a line
நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

FF, Chr, Saf: no intercharacter spacing [see 2], so this test is redundant



[4] When 'inter-character' spacing is applied by the browser equal space is added between all unligated spacing glyphs, including between the glyphs forming vowel-signs and their base characters, but ligated glyphs and non-spacing combining characters are not separated from the base.
---
add the text below, and adjust the box width so that the word ஒவ்வொருவருக்கும் appears alone on a line
check that வொ **is** separated, but that ரு and க் do **not** break apart.
தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

FF, Chr, Saf: no intercharacter spacing [see 2], so this test is redundant



