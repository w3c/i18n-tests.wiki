# Tamil

http://w3c.github.io/i18n-tests/css-text/interactive/int-initial-letters-000

I suggest selecting a value of 2 for initial-letter to run all these tests.


[1] First-letter selection will include combining characters attached to a consonant, and the styling will correctly render prescript and double-sided vowel-signs.
---
use this text

தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

and prepend it with the following, removing syllables one by one

கிகீகுகூகெகேகொகோகாகைகௌ

Saf ok


[2] Letters that have descenders will be accommodated by adding drop space.
---
use the text above with the following prepended, and delete one by one

இஒஐஔ தஜஹ ஞழ


[3] Conjuncts will be kept together
---
prepend with 
ஸ்ரீநகர்
ஶ்ரீநகர்
ஷா  maybe no words start with this, actually
 

[4] What should happen with aytam?
---
ஃபோரியர்
ஃபீசு


[5] Punctuation used at the beginning of a line in Tamil will be included in the styled text.
---
“உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

‘உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

(உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.