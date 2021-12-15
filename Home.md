# 프로젝트 변경사항 
1. 오른쪽 상단에 토글을 이용하여 데이터 소스를 선택 할 수 있게 한다. { 실시간태깅, 강의계획 }
2. 트랜드 뷰 보여줄때 막대그래프 2개씩 색을 다르게 하여 표시 { 실시간태깅, 강의계획 }
3. 식당 제외

# TODO List
1. [[Data 가공 해서 필요 정보 제공하는 function 개발]] => TODO @hskim
2. [[트랜드 보여주는 View 개발]] + 토글 => TODO @ghjeong (Done12/6)
3. [[건물, 층 view 이쁜이 작업]] => TODO @swlim (Done12/2)
4. 지도에 level bar draw 그리고 건물정보 읽어서 전체 서울대 레벨 표시하기 => TODO @swlim (Done12/2)
5. 레벨 변경시 level bar 변경, 건물, 층, 트랜드 모두 변경 ( 전체 이벤트 연결시켜야함) => TODO @ghjeong (Done 12/2)
6. 지도에 경도,위도 정보이용하여 모든 건물 점 찍기 => TODO @swlim (Done12/2)
7. 데이터 변경시 전체 그림 update 영향 주기 => TODO @swlim (Done12/6)
8. 보고서, 발표자료

# 스케쥴
## 1차 보고
* 계획 보고서 
* 계획 PPT

## 2차 보고
* 중간 PPT
* 지도에 3개 건물 표시
* 층 밀집도 그리기
* 룸 밀집도 그리기

## ~ 12/2
* (1) 인터페이스 정의해 오기 (~12/2 저녁) @상원
* (6) 해오기 (~12/2 저녁) @상원
* (5) 해오기 (~12/2 저녁) @경헌
* 목요일(12/2)저녁 ( 7시~ 10시 ) 모여서 작업하기

## ~ 12/5
*  (1) 
*  (2) 
*  (4), (3)

## 12/6 기준 TODO List
* [[Data 가공 해서 필요 정보 제공하는 function 개발]] =>  TODO @hskim , @swlim
* TrendView 날짜/주간 변경 버튼 구현 및 실제 데이터 연결 => @ghjeong (~12/7)
* FloorOccu.js 에서 
// TODO 실제 선택한 층 정보를 이용하여
// getFloorDensity(bdNumber, floor) 호출하여 roomData를 얻어야함.
// => @ghjeong  (~12/7)

### ~ 12/7
* 함수개발시 실제데이터로 연결 => @swlim, @ghjeong (Done)
* 거리두기 단계 변경시 MapContainer 다시그리기 => @swlim (~12/7) (Done)
* getUniversityCrowdDensity() 개발 => @swlim (Done)
* enumerateBuildingCrowdDensitySummary() 개발 => @swlim (Done)
* getBuildingCrowdDensity(bdNumber) 개발 => @ghjeong (Done)
* getFloorDensity(bdNumber, floor) 개발 => @ghjeong (Done)
* 룸에 마우스 오버시 수업정보 보여주기 => 시간남으면... => @swlim (Done)
* SNUBuildingCrowdDensityInfo_Wed 만들기 => @hskim (Done)
* SNUBuildingCrowdDensityInfo_x (나머지) 만들기 => 주말에 @hskim
* SNUFloorCrowdDensityInfo_Wed (룸정보포함)만들기 => @hskim (Done)
* SNUFloorCrowdDensityInfo_x (나머지) (룸정보포함) 만들기 => 주말에 @hskim
* SNUCrowdDensityTrendInfo 만들기 => @hskim (Done)
* getHalfHourTrendOfUniversityCrowdDensity(date) {return HalfHourTrend} => @swlim (Done)
* getHalfHourTrendOfBuildingCrowdDensity(bdNumber, date) {return HalfHourTrend} => @swlim (Done)
* getHalfHourTrendOfBuildingFloorDensity(bdNumber, floor, date) {return HalfHourTrend} => @swlim (Done)
* getHalfHourTrendOfBuildingRoomDensity(bdNumber, floor, roomNumber, date) {return HalfHourTrend} => @swlim (Done)
* getDayTrendOfUniversityCrowdDensity(startDate,endDate) {return DayTrend} => @swlim (Done)
* getDayTrendOfBuildingCrowdDensity(bdNumber, startDate,endDate) {return DayTrend} => @swlim (Done)
* getDayTrendOfBuildingFloorDensity(bdNumber, floor, startDate,endDate) {return DayTrend} => @swlim (Done)
* getDayTrendOfBuildingRoomDensity(bdNumber, floor, roomNumber, startDate,endDate) {return DayTrend} => @swlim (Done)
* PPT 작성 => @swlim (Done)
* 데모 준비 => @swlim (Done)

### 12/8 ~
* SNUBuildingCrowdDensityInfo_x (나머지) 만들기 => 주말에 @hskim
* SNUFloorCrowdDensityInfo_x (나머지) (룸정보포함) 만들기 => 주말에 @hskim
* SNURoomCrowdDensityInfo_x (나머지) (룸정보포함) 만들기 => 주말에 @hskim
* 교수님 커멘트 f/u
  * 색감이 공대생같다. => 빨강,노랑,녹색 색감 변경 @ghjeong,@hskim,@swlim(12/8 Done)
  * 층, 룸 선택시 검은 테두리 색감이 공대생같다. => 회색으로 변경 @swlim (12/8 Done)
  * 트랜드 View 에서 꺽은선 그래프가 함께 제공되면 더 잘 인식된다 => 논의결과 view가 너무 복잡해져서 기존 안대로 하기로 함
  * select option bar 가 4개 정도이면 라디오 버튼이 더 좋다. => 화면이 좀 지저분해지는데 trade off에 대해 논의 결과 안하기로 함
* 데이터 디버깅 및 확인
  * 21동 층 정보 이상 확인필요. => @hskim (12/14, 저녁10시)
  * 203-1 같은 3자리초과 RoomNumber 정보 확인하여 수정. => @hskim (12/14, 저녁10시)
* 데모 모드 추가 (코드의 특정줄에 특정일+시간을 기입하면 해당 날짜로 보이도록 하는 기능 추가) => @swlim (12/13 Done)
* Readme 작성 (사용방법, 제한사항(e.g. 제공하는 데이터 기간)) << 조교 요청사항 => @swlim (12/13 Done)
* 실데이터와 최종 테스트 => @ALL (12/15)

* 보고서 작성 (목차 나눠서 작성 함, 영문화도 필요) => 메일로 나누었음 @ALL
### 12/15 
* 다 이루었도다. 숙제 끝~