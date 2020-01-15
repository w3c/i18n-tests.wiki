## Test location

http://w3c.github.io/i18n-tests/css-text/interactive/int-line-break-000.html


## Test scripts, by language


### Amharic

#### [1] Words separated by the Ethiopic word separator wrap to the next line as units, taking the word separator with them. The word separator does not wrap to the beginning of a line.

Copy the following text into the test input box. Set `line-break` to `auto`, then reduce the width of the box to wrap  words, one-by-one to the next line.

እያንዳንዱ፡ሰው፡ከማንኛውም፡አገር፡ሆነ፡ከራሱ፡

* Firefox/72.0: ok
* Safari/605.1.15: ok
* Chrome/79.0.3945.117: ok




### Arabic

#### [1] Embedded Latin phrases are wrapped in reverse order of words.

Copy the following text into the test input box. Set `line-break` to `auto`, then reduce the width of the box to wrap  words, one-by-one to the next line. _Design_ should wrap before _Web_.

اختبار اختبار اختبار  Web design تصميم مواقع

* Firefox/72.0: ok
* Safari/605.1.15: ok
* Chrome/79.0.3945.117: ok




#### [2] line-break:anywhere should not split a lam-alif ligature (لا).

Copy the following text into the test input box. Set `line-break` to `anywhere`, then reduce the width of the box to wrap  characters in the last 4 words, one-by-one to the next line .

اختبار اختبار اختبار الأول الآن الإعلام لاعب

* Firefox/72.0: Depends on the font. No split for Al Bayan or Noto Naskh Arabic, but splits for Scheherazade & Amiri.
* Safari/605.1.15: ok
* Chrome/79.0.3945.117: `anywhere` not supported







### Hindi

#### [1] When `line-break` is set to `anywhere`, spacing vowel-signs are not wrapped separately from their base character, including prescript signs.

Copy the following text into the test input box. Set `line-break` to `anywhere`, then reduce the width of the box to wrap  letters, one-by-one to the next line.

परीक्षा परीक्षा परीक्षा परीक्षा परीक्षा तौर किसी आनो का

* Firefox/72.0: ok
* Safari/605.1.15: ok
* Chrome/79.0.3945.117: ok



#### [2] line-break:anywhere should not break conjuncts

Copy the following text into the test input box. Set `line-break` to `anywhere`, then reduce the width of the box to wrap  letters in the last 3 words, one-by-one to the next line.

परीक्षा परीक्षा परीक्षा परीक्षा प्रत्येक व्यक्ति

* Firefox/72.0: fails, except for क्ति (which has a prescript vowel)
* Chrome/79.0.3945.117:  `anywhere` not supported
* Safari/605.1.15: splits क्ति and क्षा, but works for the other syllables


#### [3] A line should not start with a danda character even if it is separated from the previous word by a space

Copy the following text into the test input box. Set `line-break` to `auto`, then reduce the width of the box and attempt to wrap the danda alone to the next line.

परीक्षा परीक्षा परीक्षा परीक्षा परीक्षा । और ॥

* Firefox/72.0: fail
* Chrome/79.0.3945.117: fail
* Safari/605.1.15: fail




### Javanese (in Javanese script)

#### [1] Text should wrap to the next line at the line end.

Copy the following text into the test input box. Set `line-break` to `auto`, then reduce the width of the box to wrap  text to the next line.

꧋ꦱꦧꦼꦤ꧀ꦲꦸꦮꦺꦴꦁꦏꦭꦲꦶꦫꦏꦺꦏꦤ꧀ꦛꦶꦩꦂꦢꦶꦏꦭꦤ꧀ꦢꦂꦧꦺꦩꦂꦠꦧꦠ꧀ꦭꦤ꧀ꦲꦏ꧀ꦲꦏ꧀ꦏꦁꦥꦝ꧉

* Firefox/72.0: HTML fails: the text doesn't wrap at all.  In the textarea, the text wraps on orthographic syllable boundaries.
* Safari/605.1.15: HTML fails. In textarea it wraps sequences of characters, sometimes orthographic syllables, sometimes longer sequences, sometimes it does the latter then pulls back some characters from the 2nd line as the width continues to shrink.
* Chrome/79.0.3945.117: Same as Firefox.



#### [2] Text should wrap to the next line at ZWSP.

Copy the following text into the test input box. Set `line-break` to `auto`, then reduce the width of the box to wrap  text to the next line.

꧋ꦱ​ꦧꦼ​ꦤ꧀ꦲꦸ​ꦮꦺꦴꦁ​ꦏ​ꦭ​ꦲꦶ​ꦫ​ꦏꦺ​ꦏ​ꦤ꧀ꦛꦶ​ꦩꦂ​ꦢꦶ​ꦏ​ꦭ​ꦤ꧀ꦢꦂ​ꦧꦺ​ꦩꦂ​ꦠ​ꦧ​ꦠ꧀ꦭ​ꦤ꧀ꦲ​ꦏ꧀ꦲ​ꦏ꧀ꦏꦁ​ꦥ​ꦝ꧉

* Firefox/72.0: ok
* Safari/605.1.15: ok
* Chrome/79.0.3945.117: ok





### Tamil


#### [1] line-break:anywhere should break before றை U+0BC8: TAMIL VOWEL SIGN AI, not before the ற U+0BB1: TAMIL LETTER RRA that begins the consonant cluster. It should wrap the vowel-sign together with the preceding consonant.

Copy the following text and paste it several times into the test input box, with spaces separating. Set `line-break` to `anywhere`, then reduce the width of the box to wrap successive characters to the next line.

யாவற்றையும் 

* Firefox/72.0: ok
* Safari/605.1.15: ok
* Chrome/79.0.3945.117: `anywhere` not supported

#### [2] same but with word-break: break-all

* Firefox/72.0: ok
* Safari/605.1.15: weird:
* Chrome/79.0.3945.117: weird: 

weird = breaks word between யாவ and ற்றையும் only

 
#### [3] line-break:anywhere should not break shri or ksha conjuncts

ரிக்ஷா  ஸ்ரீநகர்

* Firefox/72.0: ok for shri and for ksha, but ksha: in ரிக்ஷா leaves க் on previous line, still shaped for half a conjunct
* Chrome/79.0.3945.117: (break-all) wraps ஸ்ரீந as a single unit and ரிக்ஷா as a unit
* Safari/605.1.15: ok for shri in HTML, but leaves ஸ் behind in textarea; for ksha, in textarea leaves க் behind, in HTML initially moves whole word to next line, then puts ரி back at end of line as you decrease the window width.


#### [4] A line should not start with any of the following punctuation characters:

Set line-break and word-break to normal, then use the following text and reduce the box widths to check that the punctuation marks do not appear at the start of the 2nd line. 

இஇஇஇஇ, இ. இ: இ; இ। இ॥ இ) இ] இ} இ> இ+ இ* இ/ இ= இ_ இ| இ~ இ%

* Firefox/72.0: ok
* Chrome/79.0.3945.117: ok
* Safari/605.1.15: ok


#### [5] A line should not start with a danda character even if it is separated from the previous word by a space

இஇஇஇஇஇஇஇ இ । இ ॥

* Firefox/72.0: fail
* Chrome/79.0.3945.117: fail
* Safari/605.1.15: fail




### Tibetan

#### [1] Text breaks onto the next line after a tsek character. A tsek never appears at the beginning of a line alone.

Copy the following text into the test input box. Set `line-break` to `auto`, then reduce the width of the box to wrap  text to the next line.

སྐྱེ་བོ་རེ་རེར་རང་ཡུལ་ཐེ་བས་ཡུལ་ལུང་གང་འདྲ་ཞིག་ནས་ཕྱིར་ཐོན་བྱེད་པའམ

* Firefox/72.0: ok
* Safari/605.1.15: ok
* Chrome/79.0.3945.117: ok






