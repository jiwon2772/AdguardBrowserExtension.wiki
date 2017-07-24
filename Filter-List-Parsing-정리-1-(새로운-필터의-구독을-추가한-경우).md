-----------------------------------
### Filter List Parsing [1] (새로운 필터의 구독을 추가한 경우)
-----------------------------------
#### 초반 Process
1. content-message-handler.js의 handleMessage가 'onFilterSubscriptionChange'라는 메세지를 받는다. adguard.filters.onFilterListChange(message.filterIds)를 호출한다.
2. addAndEnableFilters(filterIds)함수를 호출한다.
3. loadNextFilter()함수를 호출한다.
4. antiBannerService.addAntiBannerFilter(filterId, callback)함수를 호출한다.
-------------------------------------
#### addAntiBannerFilter (filterId, callback)
1. filterId로 부터 Filter의 metadata를 가져온다.
2. filterMetadata를 인자로하여 loadFilterRules함수를 호출한다.
-------------------------------------
#### loadFilterRules (filterMetadata, forceRemote, callback)
1. load 성공시 적용될 successCallback함수와 실패시 적용될 errorCallback함수를 정의한 뒤 adguard.backend.loadFilterRules함수를 호출한다.
--------------------------------------
#### loadFilterRules (filterId, forceRemote, useOptimizedFilters, successCallback, errorCallback)
1. 사전에 정의되어있는 filter다운로드 url에 현재 filterId를 붙힌 새로운 url을 저장한다.
Ex) https://filters.adtidy.org/extension/chromium/filters/{filterId}.txt
2. 방금 저장한 url을 인자로하여 doLoadFilterRules함수를 호출한다.
--------------------------------------
#### doLoadFilterRules(filterId, url, successCallback, errorCallback)
1. succee라는 함수를 정의하고 executeRequestAsyn함수를 호출한다. (비동기적으로 인터넷에서 filter내용을 받아오는 함수)
---------------------------------------
#### executeRequestAsync (url, contentType, successCallback, errorCallback)
1. 새로운 XMLHttpRequest객체를 생성한다.
2. Request Header를 설정한다. 
3. Request를 전송한다. 
---------------------------------------
#### success (response) : filter rule들이 담긴 txt파일의 load가 끝나면 실행된다.
1. responseText를 저장한다.
2. 만약 가져온 Text가 없으면 errorCallback함수를 실행하고 종료한다.
3. Line Feed와 Carriage Return을 기준으로 삼고, responseText를 line단위로 split하여 어레이에 저장한다.
4. line의 수 만큼 반복문을 진행한다. 반복문의 내용은 다음과 같다.
   1. 하나의 line에 대해서 filter-rule-builder.js의 createRule(ruleText,filterId)를 호출한다.
   2. createRule함수의 결과로 반환된 객체를 rule이라는 변수에 저장한다. 
   3. rule변수를 rules라는 어레이에 push한다.
5. successCallback(rules)함수를 호출하여 완성된 rules 어레이를 전달한다.
---------------------------------------
#### successCallback (filterRules)
1. filter에 대한 몇가지 property(lastUpdateTime, lastCheckTime, loaded 등)를 설정해준다.
2. 2가지의 event이름으로 notifyListener를 호출한다.
   1. notifyListeners(adguard.listeners.SUCCESS_DOWNLOAD_FILTER, filter)
   2. notifyListeners(adguard.listeners.UPDATE_FILTER_RULES, filter, filterRules);
-----------------------------------------
#### processFilterEvent (event, filter, rules) : listener에 의해 호출된다.
1. filterEventsHistory 어레이에 새로운 객체를 push한다. {event: event, filter: filter, rules: rules}
-----------------------------------------
#### (anonymous) : timeout에 의해서 호출된다.
1. filterEventsHistory에 있는 정보를 filterEvents로 옮긴다. 
2. filterEvents속의 각 객체가 Create RequestFilter를 필요로 하는지 확인한다. (event를 보고 확인)
3. filterEvents속의 각각의 filterEvent마다 반복문 수행.
   1. eventByFilter라는 객체에 현재 확인중인 filterEvent에서의 filterId를 key로 하고 현재 확인 중인 filterEvent를 value로 하여 저장한다.
4. eventByFilter객체 속 filterId 값을 하나씩 반복문을 통해 확인한다.
   1. 현재 확인중인 filterId의 filterEvent가 rules를 storage에 저장하기를 원하는 대상인지를 확인한다. 
   2. 맞을 경우, processSaveFilterRulesToStorageEvents함수를 호출한다.
(앞의 과정을 통해 FilterRules들이 local Storage에 저장이 된것이다. 후에 저장되어있는 Filter Rules가 RequestFilter에 추가된다.)

> #### 가공된 filter rule들의 저장 및 불러오기 방식
> filterId가 224일때, filterrules_224.txt와 같은 방식으로 저장하고 있다.

------------------------------------------
![adguardfilters](https://media.oss.navercorp.com/user/7014/files/2d403798-705f-11e7-8569-4c1e7eb56108)


