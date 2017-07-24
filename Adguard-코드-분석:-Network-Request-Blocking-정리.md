### Network Request Blocking 정리
--------------------------------------
1. 브라우저가 request를 보내려할 때 마다 chrome Extension에서 제공하는 onBeforeRequest의 Listener를 호출하여 request를 전송하기 전에 처리를 해준다.
```javascript
// backgroud-page.js
browser.webRequest.onBeforeRequest.addListener(function (details) {
   if (details.tabId === -1) {
      return;
   }
   var requestDetails = getRequestDetails(details);
   return callback(requestDetails);
}, urls ? {urls: urls} : {}, ["blocking"]);
```
2. callback함수인 onBeforeRequest함수가 호출된다. 
--------------------------------------------------
[ webrequest.js ]  **onBeforeRequest ( requestDetails )**

---------------------------------------------------------
1. request에 대한 몇가지 정보를 저장한다.
```javascript
var tab = requestDetails.tab;
var requestUrl = requestDetails.requestUrl;
var requestType = requestDetails.requestType;
```
2. 현재의 requestType이 DOCUMENT 또는 SUBDOCUMENT인지 확인한다. 
    -> 맞으면 adguard.frames.recordFrame함수 call
```javascript
if (requestType === adguard.RequestTypes.DOCUMENT || requestType === adguard.RequestTypes.SUBDOCUMENT) {
         adguard.frames.recordFrame(tab, requestDetails.frameId, requestUrl, requestType);
        }
```
3. 현재의 requestType이 DOCUMENT이면 tab button의 상태를 재설정하고 return
```javascript
if (requestType === adguard.RequestTypes.DOCUMENT) {
   adguard.listeners.notifyListeners(adguard.listeners.UPDATE_TAB_BUTTON_STATE, tab, true);
   return;
}
```
4. 현재의 requestUrl이 http나 ws로 시작하는지 확인한다. 
    -> 아닌 경우, return
```javascript
if (!adguard.utils.url.isHttpOrWsRequest(requestUrl)) {
   return;
}
```
5. getReferrerUrl함수를 call하여 현재 url의 참조자를 얻어온다.
```javascript
var referrerUrl = getReferrerUrl(requestDetails);
```
6. request에 대한 rule을 가져온다.
```javascript
var requestRule = adguard.webRequestService.getRuleForRequest(tab, requestUrl, referrerUrl, requestType);
```
7. postProcessRequest: 보충설명 예정
```javascript
adguard.webRequestService.postProcessRequest(tab, requestUrl, referrerUrl, requestType, requestRule);
```
8. adguard.webRequestService.getBlockResponseByRule을 call하여 앞 과정에서 얻은 결과 rule이 redirect대상이면 redirect를 하며, redirect대상이 아니면 { cancel : true } 를 return하여 request를 취소한다.
```javascript
return adguard.webRequestService.getBlockedResponseByRule(requestRule);
```
-------------------------------------------------------------
[ webrequest.js ]  **getReferrerUrl ( requestDetails )**

-----------------------------------------------------------
* 참조자 url을 request detail로 부터 얻는다. 참조자를 선택하는 우선순위는 다음과 같다.
1. request detail 내에 존재하는 참조자 url
2. request가 생성된 frame의 url
3. main frame의 url
```javascript
function getReferrerUrl (requestDetails ) {
   return requestDetails.referrerUrl || adguard.frames.getFrameUrl( requestDetails.tab, requestDetails.requestFrameId) ||
   adguard.frames.getMainFrameUrl(requestDetails.tab);
}
```
-------------------------------------------
[ request-blocking.js ]  **getRuleForRequest (tab, requestUrl, referrerUrl, requestType)**

------------------------------------------
1. Windows/Mac/Android용 Adguard가 켜져있거나 Adguard의 protection기능을 비활성화 했을경우 처리하지않고 종료한다.
```javascript
   if (adguard.frames.isTabAdGuardDetection(tab) || adguard.frames.isTabProtocalDisabled(tab)
return;
}
```
2. 현재 tab의 metadata에 whiteList에 대한 rule이 있다면 가져온다. 
```javascript
var whitelistRule = adguard.frames.getFrameWhiteListRule(tab);
```
3. 만약 whiteList에 대한 rule이 존재하면서 whiteListRule내에 DOCUMENT Type이 존재하면 앞에서 구한 whiteRule을 그대로 return 한다.
```javascript
if (whitelistRule && whitelistRule.checkContentTypeIncluded("DOCUMENT")) {
   return whitelistRule;
}
```
4. 앞에서 whiteList Rule을 얻지 못한 경우, main frame에서 whiteList를 찾을 수 없는 것이므로, 그 참조자를 살핀다. 
```javascript
else if (!whitelistRule) {
   whitelistRule = adguard.requestFilter.findWhiteListRule(requestUrl, referrerUrl, adguard.RequestTypes.DOCUMENT);
}
```
5. requestFilter.findRuleForRequest를 호출하여 그 반환 값을 반환한다.
```javascript
return adguard.requestFilter.findRuleForRequest(requestUrl, referrerUrl, requestType, whitelistRule);
```
----------------------------------------
[ antibanner.js ]  **findRuleForRequest (requestUrl, referrerUrl, requestType, whitelistRule)**

----------------------------------------
1. getRequestFilter를 호출하여 모든 Filter의 정보를 담은 객체를 가져온 뒤 그 객체의 findRuleForRequest함수를 콜한다.
```javascript
return getRequestFilter().findRuleForRequest(requestUrl, documentUrl, requestType, documentWhitelistRule);
```
------------------------------------------
[ filters.js ]  **findRuleForRequest (requestUrl, documentUrl, requestType, documentWhitelistRule)**

------------------------------------------
1. 요청 url로 부터 hostname만을 추출하여 저장한다.
```javascript
var documentHost = adguard.utils.url.getHost(documentUrl);
```
2. 요청 url과 document의 url을 인자로하여 요청url이 thirdparty인지 확인한다.
```javascript
var thirdParty = adguard.utils.url.isThirdPartyRequest(requestUrl, documentUrl);
```
3. 현재 확인중인 요청 url이 cache에 저장되어있는지 확인한다.
```javascript
var cacheItem = this._searchRequestCache(requestUrl, documentHost, requestType);
```
4. cache값이 존재하면 cache의 결과를 return한다. (없으면 계속 진행)
```javascript
if (cacheItem) { return cacheItem[0]; }
```
5. _findRuleForRequest함수를 호출하여 현재 요청 url에 해당하는 Rule이 있는지 확인한다.
```javascript 
var rule = this._findRuleForRequest(requestUrl, documentHost, requestType, thirdParty, documentWhitelistRule);
```
6. 앞에 과정에서 얻은 결과를 cache에 저장한다.
```javascript
this._saveResultToCache(requestUrl, rule, documentHost, requestType);
```
7. rule 값을 반환한다.
```javascript
return rule;
```
--------------------------------------------
[ filters.js ]  **_findRuleForRequest (requestUrl, documentHost, requestType, thirdParty, documentWhitelistRule)**

* 요청에 해당하는 Rule을 찾아주기 위한 핵심부분
--------------------------------------------
* Step1: 현재 요청에 적용되는 Exception Rule을 먼저 찾는다.
---------------------------------------------

1. 현재 URL에 대한 white list가 있는지 확인한다. 해당하는 list가 존재하면 return한다.
```javascript
var urlWhiteListRule = this._checkWhiteList(requestUrl, documentHost, requestType, thirdParty);
```
2. 만약 UrlBlock이 설정 되면, 이 요청에 대해서는 UrlBlockingFilter를 보면 안된다.
따라서 document rule이 genericblock이나 urlblock modifier를 가지는지 확인해야한다.
```javascript 
var genericRulesAllowed = !documentWhiteListRule || !documentWhiteListRule.checkContentType("GENERICBLOCK");
var urlRulesAllowed = !documentWhiteListRule || !documentWhiteListRule.checkContentType("URLBLOCK"); 
```
------------------------------------------
* Step2: 현재 요청에 적용되는 Blocking Rule을 찾는다.

------------------------------------------
1. blocking rule을 찾는다.
```javascript
var blockingRule = this._checkUrlBlockingList(requestUrl, documentHost, requestType, thirdParty, genericRulesAllowed);
```
--------------------------------------------
* Step3: 결과를 분석한다. 첫 번째로 할 것은 basic exception rule을 분석하는 것이다.

--------------------------------------------
1. White-list Rule이 존재하고, White-list Rule이 Important옵션을 가지거나, Blocking Rule이 존재하지 않거나, Blocking Rule이 Important옵션을 가지지 않은 경우, urlWhiteListRule을 반환한다.
```javascript
if (urlWhiteListRule && (urlWhiteListRule.isImportant || !blockingRule || !blockingRule.isImportant)) {
   adguard.console.debug("White list rule found {0} for url: {1} document: {2}, requestType: {3}", urlWhiteListRule.ruleText, requestUrl, documentHost, requestType);
   return urlWhiteListRule;
}
```
2. urlRulesAllowed 값이 false인 경우, documentWhiteListRule을 return한다.
```javascript
if (!urlRulesAllowed) {
   return documentWhiteListRule;
}
```
3. Blocking Rule을 반환한다.
```javascript
if (blockingRule) {
   adguard.console.debug("Black list rule {0} found for url: {1}, document: {2}, requestType: {3}", blockingRule.ruleText, requestUrl, documentHost, requestType);
}
return blockingRule;
```
--------------------------------------------
[filters.js] **_checkUrlBlockingList ( requestUrl, refHost, requestType, thirdParty, genericRulesAllowed)**

----------------------------------------------
1. urlBlockingFilter가 null이거나, requestUrl이 null이면, null을 반환한다.
    -> 아니면, UrlFilter.prototype._isFiltered를 호출한다.
```javascript
if (this.urlBlockingFilter === null || !requestUrl) {
   return null;
}
return this.urlBlockingFilter.isFiltered(requestUrl, refHost, requestType, thirdParty, !genericRulesAllowed);
```
--------------------------------------------------
[url-filter.js]  **UrlFilter.prototype.isFiltered ( url, documentHost, requestType, thirdParty, skipGenericRules)**

------------------------------------------------
1.  importRulesTable에서 먼저 rule을 찾는다. 
```javascript
var rule = this.importantRulesTable.findRule(url, documentHost, thirdParty, requestType, !skipGenericRules);
```
2. 찾은 rule이 없다면, basicRulestable에서 rule을 찾는다.
```javascript
if (!rule) {
   rule = this.basicRulesTable.findRule(url, documentHost, thirdParty, requestType, !skipGenericRules);
 }
```
3. rule을 반환한다.
---------------------------------------
[url-filter-lookuptabs.js] **UrlFilterRuleLookup.prototype.findRule ( url, documentHost, thirdParty, contentType, genericRulesAllowed )**

------------------------------------------
1. url값이 존재하는지 확인한다.
    -> 없으면 return
``` javascript
if (!url) { return null; }
```
2. url을 lowerCase로 변환
```javascript
var urlLowerCase = url.toLowerCase();
```
3. shortcutsLookupTable.lookupRules를 호출하여 적절한 rule array가 있는지 확인한다.
```javascript
var rules = this.shortcutsLookupTable.lookupRules(urlLowerCase);
```
4. shortcutsLookupTable에서 결과를 얻었는지 확인한다.
    -> 결과가 존재하면 findFirstRule함수를 호출하여 그 중 정확히 match되는 rule하나를 뽑아낸다.
```javascript
if (rules && rules.length > 0) {
   rule = findFirstRule(rules, url, documentHost, thirdParty, contentTypes, genericRulesAllowed);
   if (rule) {
      return rule;
   }
}
```
5. 4번 과정에서 return된 값이 없을 경우 domainLookupTable.lookupRules를 호출하여 해당되는 rule array가 존재하는지 확인한다.
```javascript
rules = this.domainsLookupTable.lookupRules(documentHost);
```
6. domainLookupTable에서 얻은 결과가 있는지 확인한다.
    -> 결과가 존재하면 findFirstRule함수를 호출하여 그 중 정확히 match되는 rule하나를 뽑아낸다.
```javascript
if (rules && rules.length > 0) {
   rule = findFirstRule(rules, url, documentHost, thirdParty, contentTypes, genericRulesAllowed);
   if (rule) {
      return rule;
   }
}
```
7. 마지막으로 shortcut이 없는 rule들에 대해서 확인하는 과정을 진행한다. 
```javascript
if (this.rulesWithoutShortcuts.length > 0) {
   rule = findFirstRule(this.rulesWithoutShortcuts, url, documentHost, thirdParty, contentTypes, genericRulesAllowed);
   if (rule) {
      return rule;
   }
}
```
-------------------------------------------
[shortcuts-lookup-table.js] **ShortcutsLookupTable.prototype.lookupRules (url)**

--------------------------------------------
1. URL의 길이만큼 반복문을 수행한다. ( i = 0부터 i <= url.length - 6까지)
   1. 현재 index부터 6개의 chracter를 잘라 hash로 지정한다.
   2. hash의 값이 lookupTable에 존재하는지 확인한다. 존재할 경우 해당하는 값을 value 변수에 저장
   3. 만약 value가 존재하면 result에 추가한다.
2. result를 반환한다. 
-------------------------------------------
[url-filter-lookup-table.js] **findFirstRule (rules, url, referrerHost, thirdParty, contentTypes, genericRulesAllowed)**

--------------------------------------------
1. filterRules를 호출한다.
```javascript
return filterRules(rules, url, referrerHost, thirdParty, contentTypes, genericRulesAllowed, true);
```
------------------------------------------
[url-filter-lookup-table.js] **filterRules (rules, url, referrerHost, thirdParty, contentTypes, genericRulesAllowed, findFirst)**

--------------------------------------------
1. 현재 확인하는 request의 Type이 'DOCUMENT'인 경우, document level에서의 확인 과정으로 들어간다.
    -> 아닌경우는 *3번을 참고
--------------------------------------------
#### *3: rule array의 길이만큼 반복하면서 요청 url과 일치하는 rule찾기 
---------------------------------------------
1. isFiltered함수를 호출하여 현재 request와 일치하는 rule인지 확인한다.
```javascript
if (isFiltered(rule, url, referrerHost, thirdParty, contentTypes, genericRulesAllowed))
```
---------------------------------------------
[url-filter-lookup-table.js] **isFiltered (rules, url, referrerHost, thirdParty, contentTypes, genericRulesAllowed)**

--------------------------------------------
1. rule.isPermitted(referrerHost)를 확인한다.
2. urlFilterRule.isFilterd(url, thirdParty, contentType)의 값을 확인한다.
--------------------------------------------
[url-filter-rule.js] **UrlFilterRule.prototype.isFiltered (requestUrl, thirdParty, requestContentType)**

--------------------------------------------
1. UrlFilterRule의 checkThirdParty값이 존재하는지 확인한다.
   -> 만약 존재하면 isThirdParty의 값과 thirdParty값이 같지 않은지 확인한다.
        -> 같지 않다면, false를 return한다.
2. UrlFilterRule의 shortcut값이 존재하지만, requestUrl에 shortcut이 존재하지 않으면 false를 return한다.
3. 현재 확인중인 request의 type이 현재 확인중인 rule의 콘텐츠 형식과 교차하는지 확인합니다.
4. 현재 확인 중인 rule에 대한 정규식을 만들어서 저장한다.
5. 정규식을 만들 수 없는 형식이면 false를 return
6. 정규식과 requestUrl을 비교하여 정규식 확인의 결과가 return된다. 
```javascript
UrlFilterRule.prototype.isFiltered = function (requestUrl, thirdParty, requestContentType) {
   if (this.checkThirdParty) {
      if (this.isThirdParty != thirdParty) {
         return false;
      }
   }
   if (this.shortcut !== null && requestUrl.toLowerCase().indexOf(this.shortcut) < 0) {
      return false;
   }
   if (!this.checkContentType(requestContentType)) {
      return false;
   }
   var regexp = this.getUrlRegExp();
   if (!regexp) {
      return false;
   }
   return regexp.test(requestUrl);
};
```

