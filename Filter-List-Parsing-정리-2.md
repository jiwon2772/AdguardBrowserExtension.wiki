----------------------------------
### Filter List Parsing의 앞부분 추가 정리
----------------------------------
#### createRequestFIlter(callback)이 콜백되어 불러진다.
1. 만약 applicationRunning 값이 false이면 종료한다.
2. start변수에 현재 시간을 저장하고 로그를 남긴다. (rulesFilterMap객체를 새롭게 만든다. rulesFilterMap의 key는 FilterId이고, value는 filter내에 존재하는 모든 rule이다.)
3. loadFilterRules()함수를 콜한다.
-----------------------------------
#### loadFilterRules ()
1. dfds라는 새로운 array를 정의하고, adguardFilters에 포함된 Filter List의 갯수만큼 반복문을 시행한다.
2. loop안에서의 행동
   1. adguardFilters에서 index순서대로 하나의 Filter List정보를 filter라는 변수에 저장한다.
   2. filter.enable값이 true인지 false인지 확인하여 true인 경우만 다음과정을 진행한다. 
   3. 만약 true라면, loadFilterRulesFromStorage함수에 filter.filterId와 rulesFilterMap을 인자로 하여 호출하고 그 반환값을 dfds어레이에 넣는다. (진행됨에 따라 rulesFilterMap이 채워지게된다.)
3. 반복문이 종료되면, ruleFilterMap을 인자로하여 loadFilterRulesToRequestFilter함수를 호출하고 그 반환값을 dfds 어레이에 넣는다. (User의 Filter를 가져와서 더 해주는 과정.
4. 모든 필터들을 불러와서 request filter를 재생성한다.
--------------------------------------
#### loadAllFilterRulesDone ()
1. rulesFilterMap을 인자로 하여 onFiltersLoadedFromStorage를 호출한다.
--------------------------------------
#### onFiltersLoadedFromStorage (rulesFilterMap, callback)
1. 비어있는 requestFilter를 생성한다. 
2. async값이 true인지 false인지에 따라 동기방식으로 RequestFilter를 채울지 비동기방식으로 채울지를 결정한다.
   * 비동기방식: fillRequestFilterAsync()
   * 동기방식: fillRequestFilterSync()
----------------------------------------
#### fillRequestFilterSync()
1. rulesFilterMap에 있는 filterId들에 대해서 한번 씩 반복문을 수행한다.
   1. 현재 확인하는 filterId가 User Filter에 대한 Id인 경우 continue
   2. 현재 확인하는 filterId에 해당되는 filter rule들을 모두 rulesTexts라는 변수에 저장한다.
   3. rulesTexts를 인자로하여 addRules함수를 호출한다.
2. user Filter에 대한 filter rule들을 모두 userRules라는 변수에 저장하고, addRules를 호출한다.
-----------------------------------------
#### addRules (filterId, rulesTexts, startIdx, endIdx)
1. rulesTexts가 존재하는지 확인한다.
2. rulesTexts의 갯수만큼 반복문을 수행한다.
   1. uniqueRules에 존재하는 rule인지를 확인하여 이미 존재하면 continue, 존재하지 않으면 uniqueRules에 key:ruleText, value:true를 넣어준다. (중복을 제거하기 위하여)
   2. addguard.rules.builder.createRule을 호출하여, rule특징에 맞는 rule객체를 만들어서 반환한다. (Filter Parsing에 대한 다른 글 참고)
   3. 반환된 rule객체를 인자로 하여 RequestFilter.addRule함수를 호출한다.
------------------------------------------
#### RequestFilter.prototype.addRule (rule)
1. rule이 null값 이거나, ruleText가 없는 경우 error에 대한 log를 찍고 종료한다.
2. rule을 rule의 Type에 따라 분류하여 각각의 Filter 어레이에 추가한다. (cspFilter, urlWhiteFilter, urlBlockingFilter, cssFilter, scriptFilter
