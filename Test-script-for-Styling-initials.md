## General

### initial-letter styling


#### • `initial-letter` increases the size of text it is applied to.
[test: int-initial-letters](http://w3c.github.io/i18n-tests/css-text/interactive/int-initial-letters-000)
Add the following text. Test passes if the initial character is 2 lines high when `initial-letters` or `-webkit-initial-letter` is set to 2.

வாழ்வதற்கும், சுதந்திரத்திற்கும் பாதுகாப்பிற்கும் சகலரும் உரிமையுடையோராவர்.

* Firefox/72.0 fails
* Chrome/79.0.3945.117 fails
* Safari/605.1.15 works with -webkit extension only









## Tamil

### ::first-letter selection

#### [1] ::first-letter will select grapheme clusters (ie. base + combining characters) as a basic unit, including prescript and double-sided vowel-signs.

[test:int-first-letter](http://w3c.github.io/i18n-tests/css-text/interactive/int-first-letter-000)
Add the following text, then remove code points one by one until you reach |. Test passes if the colouring affects a base character plus all following combining characters.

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


#### • `initial-letter` increases the size of text it is applied to.
[test: int-initial-letters](http://w3c.github.io/i18n-tests/css-text/interactive/int-initial-letters-000)
Add the following text. Test passes if the initial character is 2 line high.

வாழ்வதற்கும், சுதந்திரத்திற்கும் பாதுகாப்பிற்கும் சகலரும் உரிமையுடையோராவர்.

* Firefox/72.0 fails
* Chrome/79.0.3945.117 fails
* Safari/605.1.15 works with -webkit extension only




#### • When `initial-letter` is applied, the alphabetic baseline will match the baseline of the paragraph text on the line specified for initial size.
Use the following text, and delete leading syllables one by one.

சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

* Safari/605.1.15 ok (-webkit extension only)
* Firefox/72.0, Chrome/79.0.3945.117 n/a





#### • When `initial-letter` is applied, letters that have descenders will be accommodated by opening up an additional line.
[test: int-initial-letters](http://w3c.github.io/i18n-tests/css-text/interactive/int-initial-letters-000)
Add the following text. Delete leading syllables one by one.

இஒஐஔ தஜஹ ஞழ தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

* Safari/605.1.15 ok (-webkit extension only)
* Firefox/72.0, Chrome/79.0.3945.117 n/a
