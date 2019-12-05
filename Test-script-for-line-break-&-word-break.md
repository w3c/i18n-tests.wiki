http://w3c.github.io/i18n-tests/css-text/line-breaking/exp-generic-line-break-000.html


# Tamil


[1] line-break:anywhere should break before U+0BC8: TAMIL VOWEL SIGN AI, not before the U+0BB1: TAMIL LETTER RRA that begins the consonant cluster. It should wrap the vowel-sign together with the preceding consonant.
---
யாவற்றையும்

FF ok

Saf ok

Ch anywhere not supported

[2] same but with word-break: break-all
---
FF ok

Saf weird:

Ch weird: 

weird = breaks word between யாவ and ற்றையும் only

 
[3] line-break:anywhere should not break shri or ksha conjuncts
---
ரிக்ஷா  ஸ்ரீநகர்

FF ok for shri and for ksha, but ksha: in ரிக்ஷா leaves க் on previous line, still shaped for half a conjunct

Ch (break-all) wraps ஸ்ரீந as a single unit and ரிக்ஷா as a unit

Saf ok for shri in HTML, but leaves ஸ் behind in textarea; for ksha, in textarea leaves க் behind, in HTML initially moves whole word to next line, then puts ரி back at end of line as you decrease the window width.


[4] A line should not start with any of the following punctuation characters:
---
இஇஇஇஇ,இ.இ:இ;இ।இ॥இ)இ]இ}இ>இ+இ*இ/இ=இ_இ|இ~இ%

FF ok

Ch ok

Saf ok

[5] A line should not start with a danda character even if it is separated from the previous word by a space
---
இஇஇஇஇஇஇஇ இ । இ ॥

FF fail

Ch fail

Saf fail



