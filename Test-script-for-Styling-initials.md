## Tamil

### ::first-letter selection

#### [1] ::first-letter will select grapheme clusters (ie. base + combining characters) as a basic unit, including prescript and double-sided vowel-signs.

<a target="_blank" href="http://w3c.github.io/i18n-tests/css-text/interactive/int-first-letter-000">Link to test.</a>
Use the following text, then remove code points one by one until you reach |. Test passes if the colouring affects a base character plus all following combining characters.

கிகீகுகூகா கெகேகை கொகோகௌ | தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

* Firefox/72.0 ok
* Saf ok



#### [2] First-letter selection will keep conjuncts together.

<a target="_blank" href="http://w3c.github.io/i18n-tests/css-text/interactive/int-first-letter-000">Link to test.</a>
Use the following text, then remove code points one by one until you reach |. Test passes if the colouring affects the whole conjunct.

ஸ்ரீநகர் 
ஶ்ரீநகர்
க்ஷ | தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.
 
* Firefox/72.0 ok




#### [3] [Exploratory] What will :first-letter select when with aytam precedes a syllable?

<a target="_blank" href="http://w3c.github.io/i18n-tests/css-text/interactive/int-first-letter-000">Link to test.</a>
Use the following text. Check the initial state, then remove the first word and check again. Look to see whether the highlight applies only to the aytam, or to the aytam plus the following syllable.

ஃபோரியர்
ஃபீசு
| தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

* Firefox/72.0 selects the aytam only.



#### [4] :first-letter will select punctuation used at the beginning of a line in addition to the following letter(s).

<a target="_blank" href="http://w3c.github.io/i18n-tests/css-text/interactive/int-first-letter-000">Link to test.</a>
Copy each of the following lines to the test, one by one. Test passes if the punctuation and the following character are highlighted.

“தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

‘தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

(தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

* Firefox/72.0 ok


### initial-letter styling


#### [1] Letters that have descenders will be accommodated by adding drop space.
<a target="_blank" href="http://w3c.github.io/i18n-tests/css-text/interactive/int-initial-letters-000">Use this test.</a>
Add the following text, and delete leading syllables one by one.

இஒஐஔ தஜஹ ஞழ தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

#### [2] The alphabetic baseline will match the baseline of the paragraph text on the line specified for initial size.
Use the following text, and delete leading syllables one by one.

சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.


