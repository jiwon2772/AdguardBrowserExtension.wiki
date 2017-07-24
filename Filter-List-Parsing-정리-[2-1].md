-----------------------------------
### Filter List Parsing [2-1] 
----------------------------------
[filter-rule-builder.js] **createRule ( ruleText, filterId )**

-----------------------------------
1. ruleText가 존재하는지 확인 
   -> 존재하면 trim하여 저장, 존재하지 않으면 null 저장
```javascript
ruleText = ruleText ? ruleText.trim() : null;
if (!ruleText) {
   return null;
}
```
2. ruleText가 '!'로 시작하거나 'adg_start_style_inject', '$$' 또는 '%%' 중 하나를 포함하는 경우, return되어 종료된다. ( empty 또는 comment )
```javascript
if (StringUtils.startWith(ruleText, api.FilterRule.COMMENT) ||
   StringUtils.contains(ruleText, api.FilterRule.OLD_INJECT_RULES) ||
   StringUtils.contains(ruleText, api.FilterRule.MASK_CONTENT_RULE) ||
   StringUtils.contains(ruleText, api.FilterRule.MASK_JS_RULE)) {
   return null;
}
```
3. ruleText가 '@@'로 시작되면 api.UrlFilterRule을 호출한다. ( White List 대상임을 의미 )
```javascript
if( StringUtils.startWith(ruleText, api.FilterRule.MASK_WHITE_LIST)) {
   rule = new api.UrlFilterRule(ruleText, filterId);
}
```
4. ruleText가 '##'을 포함하거나, '#@#'을 포함하는 경우 ( CSS에 관련된 것 ), api.CssFilterRule을 호출
```javascript
else if (StringUtils.contains(ruleText, api.FilterRule.MASK_CSS_RULE) || StringUtils.contains(ruleText, api.FilterRule.MASK_CSS_EXCEPTION_RULE)) {
   rule = new api.CssFilterRule(ruleText, filterId);
}
```
5. ruleText가 '#$#'을 포함하거나, '#@%#을 포함하는 경우 ( CSS Injection과 관련 ), api.CssFilterRule을 호출
```javascript
else if (StringUtils.contains(ruleText, api.FilterRule.MASK_CSS_INJECT_RULE) || StringUtils.contains(ruleText, api.FilterRule.MASK_CSS_EXCEPTION_INJECT_RULE)) {
   = new api.CssFilterRule(ruleText, filterId);
}
```
6. ruleText가 '#%#'을 포함하거나 '#@%#'을 포함하는 경우 ( script와 관련 ), api.ScriptFilterRule을 호출
```javascript
else if (StringUtils.contains(ruleText, api.FilterRule.MASK_SCRIPT_RULE) || StringUtils.contains(ruleText, api.FilterRule.MASK_SCRIPT_EXCEPTION_RULE)) {
   rule = new api.ScriptFilterRule(ruleText, filterId);
}
```
7. 앞에서 해당되지 않은 경우는 api.UrlFilterRule을 호출한다.
```javascript
else {
   rule = new api.UrlFilterRule(ruleText, filterId);
}
```
8. 앞에 과정에서 얻은 rule을 반환한다.
--------------------------------------
[url-filter-rule.js] **UrlFilterRule ( rule, filterId )**

---------------------------------------
1. Parse rule text
```javascript
var parsedResult = parseRuleText( rule );
```
2. Load options
```javascript
if (parseResult.options) {
   this._loadOptions(parseResult.options);
}
```
3. Exception rule flag
```javascript
if (parseResult.whiteListRule) {
   this.whiteListRule = true;
}
```
4. 정규식에 해당하는지 확인한다.
    -> 정규식인 경우 별도의 처리를 해준다.
```javascript
this.isRegexRule = adguard.utils.strings.startWith(urlRuleText, UrlFilterRule.MASK_REGEX_RULE) &&
   adguard.utils.strings.endsWith(urlRuleText, UrlFilterRule.MASK_REGEX_RULE) ||
   urlRuleText === '' ||
   urlRuleText === UrlFilterRule.MASK_ANY_SYMBOL;
```
5. 정규식이 아니라면, findShortcut을 호출하여 shortcut을 찾는다.
```javascript
else {
   this.shortcut = findShortcut(urlRuleText);
}
```
----------------------------------------
[url-filter-rule.js] **parseRuleText ( ruleText )**

-----------------------------------------
1. ruleText가 '@@'로 시작하는지 확인한다. ( whitelist를 확인하기 위해서 )
   -> 맞으면 '@@'을 지운 substring을 저장하고, whiteListRule값을 true로 바꿔준다.
```javascript
if (adguard.utils.strings.startWith(urlRuleText, api.FilterRule.MASK_WHITE_LIST)) {
   startIndex = api.FilterRule.MASK_WHITE_LIST.length;
   urlRuleText = urlRuleText.substring(startIndex);
   whiteListRule = true;
}
```
2. ruleText의 시작과 끝이 '/'이고 'replace='을 포함하지 않으면, parseOptions를 false로 바꾼다. (정규식을 확인하기 위해서)
```javascript
if (adguard.utils.strings.startWith(urlRuleText, api.UrlFilterRule.MASK_REGEX_RULE) &&
   adguard.utils.strings.endsWith(urlRuleText, api.UrlFilterRule.MASK_REGEX_RULE) &&
   !adguard.utils.strings.contains(urlRuleText, api.UrlFilterRule.REPLACE_OPTION + '=')) {
   parseOptions = false;
}
```
3. parsOption이 true이면, 다음의 과정을 진행한다.
   * lastindex - 1의 문자부터 하나씩 앞으로 살펴주면서 다음의 과정을 반복한다.
      1. 현재 위치에서의 character가 '$'인지 확인
          -> 맞으면 다음의 과정을 진행한다.
           1. 만약 '$'의 위치가 index 0보다 크고, '$' 앞 문자가 '\'이면 foundEscape의 값을 true로 바꿔준다.
               -> 아닐 경우, 다음의 과정을 진행한다.
               1. urlRuleText에 $이후는 지운 substring을 저장한다.
               2. '$'이후의 substring을 options라는 이름으로 저장한다. 
```javascript
if (parseOptions) {
   var foundEscaped = false;
   for (var i = (ruleText.length - 2); i >= startIndex; i--) {
      var c = ruleText.charAt(i);
      if (c == UrlFilterRule.OPTIONS_DELIMITER) {
      if (i > 0 && ruleText.charAt(i - 1) == ESCAPE_CHARACTER) {
         foundEscaped = true;
      }  else {
         urlRuleoptions = options.replace(ES}
      }
}
```
4.  punycode로 변환해준다.
```javascript
urlRuleText = getAsciiDomainRule( urlRuleText );
```
5. 앞에서 구한 urlRuleText, options, whiteListRule을 반환한다.
----------------------------------
[url-filter-rule.js] **UrlFilterRule.prototoype._loadOptions ( options )**

---------------------------------
1. options변수를 ','단위로 짤라 해당 Filter가 가지고있는 모든 option들을 optionPars라는 array에 저장한다.
```javascript
var optionsParts = options.split(api.FilterRule.COMA_DELIMITER);
```
2. option의 갯수만큼 반본문을 수행
   (한 개의 option에 대해서)
   1. option을 '='을 기준으로 split한다.
   2. switch문을 통해서 option의 type에 따라 property를 지정
----------------------------------
[url-filter-rule.js] **findShortcut ( urlmask )**

-----------------------------------
1. urlmask를 '*', '^', '|'단위로 자른다.
```javascript
var parts = urlmask.split(/[*^|]/);
```
2. 자른 뒤 각각의 part중 길이가 가장 긴 part를 반환한다.
```javascript
for (var i = 0; i < parts.length; i++) {
   var part = parts[i];
   if (part.length > longest.length) {
      longest = part;
   }
}
return longest ? longest.toLowerCase() : null;
```
-----------------------------------------------
![createrule](https://media.oss.navercorp.com/user/7014/files/45a78d80-7060-11e7-8a27-23db43148ed2)



