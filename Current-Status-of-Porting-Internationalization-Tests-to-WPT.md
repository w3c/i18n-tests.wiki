## To be ported

### Custom Counter Styles

These are exploratory tests: https://w3c.github.io/i18n-tests/results/custom-counter-styles

### [wpt/html/](https://github.com/web-platform-tests/wpt/tree/master/html)

Internationalization tests:

* https://www.w3.org/International/tests/#html5-devt
  * https://github.com/w3c/i18n-tests/tree/gh-pages/html

### [wpt/encoding/](https://github.com/web-platform-tests/wpt/tree/master/encoding)

It seems to cover the singlebyte and multibyte encodings, although the structure of the tests are different from the tests in https://www.w3.org/International/tests/#encoding-spec

## Done (or partially done)

### [wpt/css/css-counter-styles/](https://github.com/web-platform-tests/wpt/tree/master/css/css-counter-styles)

* https://github.com/web-platform-tests/wpt/pull/11886
  * Already covered by some Mozilla tests. PR was closed.

### [wpt/css/css-ruby/](https://github.com/web-platform-tests/wpt/tree/master/css/css-ruby)

* https://github.com/web-platform-tests/wpt/pull/14494 (ruby-position, waiting for review)
* https://github.com/web-platform-tests/wpt/pull/14498 (ruby-align, waiting for review)
* https://github.com/web-platform-tests/wpt/pull/14581 (ruby-merge, waiting for review)

See also https://github.com/web-platform-tests/wpt/tree/master/css/vendor-imports/mozilla/mozilla-central-reftests/ruby for more ruby tests in WPT.

### [wpt/css/css-syntax/](https://github.com/web-platform-tests/wpt/tree/master/css/css-syntax)

Internationalization tests: https://www.w3.org/International/tests/#css3-syntax

Pull request(s):

https://github.com/web-platform-tests/wpt/pull/15514 (waiting for review)

### [wpt/css/css-text/](https://github.com/web-platform-tests/wpt/tree/master/css/css-text)

Internationalization tests:

* https://github.com/w3c/i18n-tests/tree/gh-pages/css-text
  * https://www.w3.org/International/tests/#css3-text

#### [hyphens](https://github.com/w3c/i18n-tests/tree/gh-pages/css-text/hyphens)

Test result page: https://w3c.github.io/i18n-tests/results/hyphens

[A test](https://github.com/web-platform-tests/wpt/commit/59b6c37f2b02362566e19aba7299434f00de2258#diff-b85ab1ae31d8eb15a86c6a52ee2de66d) written by Florian basically did the same thing with [another test](https://github.com/w3c/i18n-tests/blob/gh-pages/css-text/hyphens/hyphens-auto-003.html) written by Richard. The i18n test is a manual test, and WPT test has no control condition. If we want to keep both tests, we need to rename one of them.

#### [letter-spacing](https://github.com/w3c/i18n-tests/tree/gh-pages/css-text/letter-spacing-property)

These are exploratory tests.

#### [shaping](https://github.com/w3c/i18n-tests/tree/gh-pages/css-text/shaping)

Pull request(s):

* https://github.com/web-platform-tests/wpt/pull/15309 (merged)

#### [text-transform](https://github.com/w3c/i18n-tests/tree/gh-pages/css-text/text-transform)

Related issue(s):

* https://github.com/web-platform-tests/wpt/issues/13505

#### [word-break](https://github.com/w3c/i18n-tests/tree/gh-pages/css-text/word-break)

There's a change from WPT: https://github.com/w3c/i18n-tests/pull/7

### [wpt/css/css-text-decor/](https://github.com/web-platform-tests/wpt/tree/master/css/css-text-decor)

Internationalization tests: https://www.w3.org/International/tests/#css3-text-decor

Pull request(s):

* https://github.com/web-platform-tests/wpt/pull/16130 (text-decoration, merged)
* https://github.com/web-platform-tests/wpt/pull/16211 (text-decoration-line, merged)
* https://github.com/web-platform-tests/wpt/pull/16287 (text-decoration-style, waiting for review)
* https://github.com/web-platform-tests/wpt/pull/16297 (text-underline-position, merged)
* https://github.com/web-platform-tests/wpt/pull/16324 (text-emphasis, waiting for review)
* https://github.com/web-platform-tests/wpt/pull/16418 (text-emphasis-style, waiting for review)
* https://github.com/web-platform-tests/wpt/pull/16429 (text-emphasis-position, waiting for review)

#### text-decoration-skip

xfq: I suggest we port the tests later, because major changes might happen to it, according to:

* https://github.com/w3c/csswg-drafts/issues/707
* https://github.com/w3c/csswg-drafts/issues/727
* https://github.com/w3c/csswg-drafts/issues/843
* https://github.com/w3c/csswg-drafts/issues/962
* https://github.com/w3c/csswg-drafts/issues/2817
* https://github.com/w3c/csswg-drafts/issues/2818
* https://github.com/w3c/csswg-drafts/issues/2885
* https://github.com/w3c/csswg-drafts/issues/3393

### [wpt/css/css-writing-modes/](https://github.com/web-platform-tests/wpt/tree/master/css/css-writing-modes)

#### vertical writing mode

Pull request(s):

* https://github.com/web-platform-tests/wpt/pull/16576 (merged)

#### [text-orientation](https://github.com/w3c/i18n-tests/tree/gh-pages/css-writing-modes/text-orientation)

Similar tests exist: https://w3c-test.org/css/css-writing-modes/

#### [text-combine-upright](https://github.com/w3c/i18n-tests/tree/gh-pages/css-writing-modes/text-combine-upright)

Pull request(s):

* https://github.com/web-platform-tests/wpt/pull/16770 (merged)

### [wpt/css/selectors/](https://github.com/web-platform-tests/wpt/tree/master/css/selectors)

#### [selector-normalization](https://w3c.github.io/i18n-tests/results/selector-normalization)

These are exploratory tests: https://w3c.github.io/i18n-tests/results/selector-normalization

### [wpt/css/css-pseudo/](https://github.com/web-platform-tests/wpt/tree/master/css/css-pseudo)

Pull request(s):

* https://github.com/web-platform-tests/wpt/pull/17023 (waiting for review)
