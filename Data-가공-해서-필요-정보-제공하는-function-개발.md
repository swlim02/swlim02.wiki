# DB Schema

time(30분단위) | bdNumber* | bdName | capacity | occupancy
 
time(30분단위) | bdNumber* | floor* | capacity | occupancy

time(30분단위) | bdNumber* | floor* | roomNumber* | className | classStartTime | classEndTime | capacity | occupancy

(식당도 동일하게 처리), (속도 향상을 위해서 중복정보 사용, 정규화 지양), (*PK)

# Interface 

### 현재 밀집도 얻어오는 interfaces
_바코드로 정보를 읽어오는 경우 함수이름 마지막에_ '_bq'를 붙여서 구분_
 
    getUniversityCrowdDensity() {return UniversityCrowdDensity}

    UniversityCrowdDensity=
    {
       "capacity" : 180000,
       "occupancy" : 90000
    }

    enumerateBuildingCrowdDensitySummary {return BuildingCrowdDensitySummary_arr}
    
    BuildingCrowdDensitySummary_arr=
    [{"bdNumber": "301","bdName": "제1공학관",capacity" : 1800,"occupancy" : 900,
       "latitude" : 37.45016, "longitude" : 126.95259},
     {"bdNumber": "302","bdName": "제2공학관",capacity" : 1100,"occupancy" : 100, 
       "latitude" : 37.44887, "longitude" : 126.95265},
     {"bdNumber": "33","bdName": "공학관4",capacity" : 777,"occupancy" : 367, 
       "latitude" : 37.45625, "longitude" : 126.95084}]
    
    getBuildingCrowdDensity(bdNumber) {return BuildingCrowdDensity}

    BuildingCrowdDensity=
    {
       "bdNumber": "301",
       "bdName": "제1공학관",
       "floors" : [
          { 
          "floor" : 1,
          "capacity" : 180,
          "occupancy" : 90
          },
          {
          "floor" : 2,
          "capacity" : 100,
          "occupancy" : 10
          },
          {
          "floor" : 3,
          "capacity" : 200,
          "occupancy" : 23
          }
       ]
    }

    getFloorDensity(bdNumber, floor) {return FloorCrowdDensity}

    FloorCrowdDensity=
    { 
       "bdName" : "제1공학관", 
       "floor" : 1,
       "children" : [
          { 
          "roomNumber" : 101,
          "capacity" : 20,
          "occupancy" : 5,
          "className" : "현수님찬양",
          "classStartTime" : "TEXT시간",
          "classEndTime" :  "TEXT시간"
          },
          { 
          "roomNumber" : 102,
          "capacity" : 50,
          "occupancy" : 22,
          "className" : "현수님찬양",
          "classStartTime" : "TEXT시간",
          "classEndTime" :  "TEXT시간"
          },
          { 
          "roomNumber" : 103,
          "capacity" : 100,
          "occupancy" : 0,
          "className" : "현수님찬양",
          "classStartTime" : "TEXT시간",
          "classEndTime" :  "TEXT시간"
          }
       ]
    }

### 밀집도 트랜드 얻어오는 interfaces

    getHalfHourTrendOfUniversityCrowdDensity(date) {return HalfHourTrend} // date format: 2013-10-21

    getHalfHourTrendOfBuildingCrowdDensity(bdNumber, date) {return HalfHourTrend}

    getHalfHourTrendOfBuildingFloorDensity(bdNumber, floor, date) {return HalfHourTrend}

    getHalfHourTrendOfBuildingRoomDensity(bdNumber, floor, roomNumber, date) {return HalfHourTrend}

    HalfHourTrend=  // 9:30~
    {
       "capacity" : 300000,
       "reserve_occupancy_trend" : [ //per 15 mins
          20000, 30000, 10000, 20000, 30000, 10000, 20000, 30000, 10000, 
          20000, 30000, 10000, 20000, 30000, 10000, 20000, 30000, 10000 ],
       "bq_occupancy_trend" : [ //per 15 mins
          20000, 30000, 10000, 20000, 30000, 10000, 20000, 30000, 10000, 
          20000, 30000, 10000, 20000, 30000, 10000, 20000, 30000, 10000 ]
    }

    getDayTrendOfUniversityCrowdDensity(startDate,endDate) {return DayTrend} // Date format: 2013-10-21

    getDayTrendOfBuildingCrowdDensity(bdNumber, startDate,endDate) {return DayTrend}

    getDayTrendOfBuildingFloorDensity(bdNumber, floor, startDate,endDate) {return DayTrend}

    getDayTrendOfBuildingRoomDensity(bdNumber, floor, roomNumber, startDate,endDate) {return DayTrend}

    DayTrend=  // startDay ~ endDay
    {
       "capacity" : 300000,
       "reserve_occupancy_trend" : [ //per day
          20000, 30000, 10000, 20000, 30000, 10000, 20000, 30000, 10000, 
          20000, 30000, 10000, 20000, 30000, 10000, 20000, 30000, 10000 ],
       "bq_occupancy_trend" : [ //per day
          20000, 30000, 10000, 20000, 30000, 10000, 20000, 30000, 10000, 
          20000, 30000, 10000, 20000, 30000, 10000, 20000, 30000, 10000 ]
    }