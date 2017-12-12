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
    }

    //Monthly 스케쥴, 예를들면 보강 같은 일반일정
    GeneralTimeUnit = {
      String name;
      String location;
      String text;
      Number startHour;
      Number startMinute;
      Number endHour;
      Number endMinute;
      Date date;
    }
    
    //강의
    Lecture = {
      String name;
      String instructor;
      String homepage;
      //Number credit; //학기당 학점계산 파트는 시간상 아직은 계획에 없음.
      List<Schedule> scheduleList;
    }

    //Weekly 스케쥴, 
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
    }

## JSON 포멧

    {
      "name": "1학기 시간표",
      "lectureList": [
        {
          "name": "취침학개론",
          "instructor": "최드르렁",
          "homepage":"http://www.durrung.hanyang.ac.kr/lec/sleep2040.html",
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
          "homepage":"http://www.zrg.hanyang.ac.kr/class/slp4044/2017",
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
          "text": "특별 초청 강의, 다 듣고 마지막에 상품권 추첨하는거 잊지 않기",
          "startHour": 13,
          "startMinute": 0,
          "endHour": 15,
          "endMinute": 0,
          "date": {
            "year": 2017,
            "month": 12,
            "day": 15
          }
        }
      ]
    }