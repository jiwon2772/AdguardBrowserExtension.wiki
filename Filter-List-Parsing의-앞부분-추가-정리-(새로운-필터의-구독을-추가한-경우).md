-----------------------------------
### Filter List Parsing (새로운 필터의 구독을 추가한 경우)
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
