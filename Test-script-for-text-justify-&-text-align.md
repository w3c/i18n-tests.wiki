## Test location
http://w3c.github.io/i18n-tests/css-text/interactive/int-text-justify-000.html


## Test scripts, by language

### Japanese


#### [1] When only kanji/kana characters are present, `text-align-last: justify` will add equal spacing between all characters on the last line.

Add the text below. Set `text-align-last` to `justify`, and adjust the box width so that the last line doesn't fill the box.

すべての人間は生まれながらにして自由でありかつ尊厳と権利とについて平等である

* Firefox/72.0 ok, but only if the language of the text is set to Japanese.
* Safari/605.1.15: ok, regardless of the language set.
* Chrome/79.0.3945.117 `text-align-last` not supported.






### Tamil


#### [1] With just `text-align:justify` set, the browser will justify the text in HTML and in a textarea.

Add the text below, and adjust the box width.

தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

* Firefox/72.0, Safari/605.1.15: no justification for the textarea
* Chrome/79.0.3945.117 ok


#### [2] When large gaps appear between words the browser will automatically expand/contract the inter-character spacing to reduce the size of the gaps. 

Add the text below, and adjust the box width.

தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

* Firefox/72.0, Chrome/79.0.3945.117, Safari/605.1.15: no 


 
#### [3] When a narrow column means that only one word fits on a line, the word will be stretched to fit the whole width of the column.

Add the text below, and adjust the box width so that the word ஒவ்வொருவருக்கும் appears alone on a line.

நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

* Firefox/72.0, Chrome/79.0.3945.117, Safari/605.1.15: no intercharacter spacing [see 2], so this test is redundant



#### [4] When 'inter-character' spacing is applied by the browser equal space is added between all unligated spacing glyphs, including between the glyphs forming vowel-signs and their base characters, but ligated glyphs and non-spacing combining characters are not separated from the base.

Add the text below, and adjust the box width so that the word ஒவ்வொருவருக்கும் appears alone on a line. 
Check that வொ **is** separated, but that ரு and க் do **not** break apart.

தனது சொந்த நாடு உட்பட ஏதேனும் நாட்டை விட்டுச் செல்லவும் தத்தமது நாட்டுக்குத் திரும்பவும் ஒவ்வொருவருக்கும் உரிமையுண்டு.

* Firefox/72.0, Chrome/79.0.3945.117, Safari/605.1.15: no intercharacter spacing [see 2], so this test is redundant




### Tibetan


#### [1] With just `text-align:justify` set, the browser will justify the text in HTML and in a textarea.

Add the text below, and adjust the box width.

རྒྱལ་ཁབ་ཐམས་ཅད་ཀྱི་དོན་དུ་ཡོངས་ཁྱབ་གསལ་བསྒྲགས་འགྲོ་བ་མིའི་ཐོབ་ཐང་འདི་དག་ཀུན་གྱི་མིག་དཔེ་ལྟ་བུར་ཡོངས་སུ་འགྲུབ་པར་བྱེད་པའི་མཐའ་དོན་སྙིང་པོ་ནི་སྐྱེ་བོ་རེ་རེ་དང༌།

* Firefox/72.0 fail. 
* Safari/605.1.15: fail
* Chrome/79.0.3945.117 fail


