##  Ajax통신을 위해 필요한 객체 구조

    ClassName{

      Field0;
      Field1;
      ...

    }



    TimeTable = {
      String name; //semester 대신 사용
      List<Lecture> lectureList;
      List<GeneralTimeUnit> exceptionalSchduleList;
      Date date;
    }

    GeneralTimeUnit = {

      String name;
      String location;
      Number startHour;
      Number startMinute;
      Number endHour;
      Number endMinute;
      Date date;
    }

    Lecture = {
      String name;
      String instructor;
      List<Schedule> scheduleList;  
    }

    Schedule = {
      Number startHour;
      Number startMinute;
      Number endHour;
      Number endMinute;
      Week week;
      String location;
      Boolean isCanceled;
    }

    Week = [Mon:0, Tue:1, Wed:2, Thu:3, Fri:4, Sat:5, Sun:6]

    Date = {
      Number year;
      Number month; //0~11 대신 1~12를 사용.
      Number day;  // 0~30 대신 1~31을 사용.
      Week week;   // 일단 넣기로,,
    }

## JSON 포멧

    {
      "name": "1학기 시간표",
      "lectureList": [
        {
          "name": "취침학개론",
          "instructor": "최드르렁",
          "scheduleList": [
            {
              "startHour": 10,
              "startMinute": 0,
              "endHour": 11,
              "endMinute": 30,
              "week": 0,
              "location": "제1 취침관 201호",
              "isCanceled": false
            },
            {
              "startHour": 10,
              "startMinute": 0,
              "endHour": 12,
              "endMinute": 30,
              "week": 2,
              "location": "제3 숙면관 403호",
              "isCanceled": false
            }
          ]
        },
        {
          "name": "대학수면학특론",
          "instructor": "쿨쿨자",
          "scheduleList": [
            {
              "startHour": 13,
              "startMinute": 0,
              "endHour": 16,
              "endMinute": 0,
              "week": 0,
              "location": "컨퍼런슬립홀 중강당",
              "isCanceled": false
            },
            {
              "startHour": 9,
              "startMinute": 0,
              "endHour": 10,
              "endMinute": 30,
              "week": 3,
              "location": "제1 숙면관 203호",
              "isCanceled": false
            }
          ]
        }
      ],
      "exceptionalSchduleList": [
        {
          "name": "현대꿈해석학 초청강사특강",
          "location": "컨퍼런슬립홀 중강당",
          "startHour": 13,
          "startMinute": 0,
          "endHour": 15,
          "endMinute": 0,
          "date": {
            "year": 2017,
            "month": 12,
            "day": 15,
            "week": 4
          }
        }
      ],
      "date": {
        "year": 2017,
        "month": 12,
        "day": 12,
        "week": 1
      }
    }