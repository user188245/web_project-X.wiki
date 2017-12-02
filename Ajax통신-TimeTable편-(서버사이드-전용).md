##  Ajax통신을 위해 필요한 객체 구조



    ClassName{

      Field0;
      Field1;
      ...

    }



    TimeTable = {
      String Name;
      List<Lecture> LectureList;
      List<GeneralTimeUnit> ExceptionalSchduleList;
    }

    GeneralTimeUnit = {
      String Name;
      Date date;
      Boolean isCancel; // or Postpone
      String Location; // 만약 isCancel == True 이면 Null값.
    }

    Lecture = {
      String Name;
      String Instructor;
      List<Schedule> ScheduleList;
      String SeparatingColor;
    }

    Schedule = {
      Number Start-Hour;
      Number Start-Minute;
      Number End-Hour;
      Number End-Minute;
      Week week;
      String Location;
    }



### Ajax 통신 개요

클라이언트가 로그인을 한 뒤, 서버에 세션값을 보내주면,
서버는 "현재시간"을 기준으로 한 클라이언트의 TimeTable객체를 보내준다.
서버는 ExceptionalSchduleList을 TimeTable에 채워넣는 방법으로 "현재시간"을 기준으로 한 주에 존재하는 모든 GeneralScheduleUnit을 채워 넣어 준다.

클라이언트가 "다음 주 혹은 저번 주, 아니면 그 이외 주" 에 해당되는 정보를 보기 위해 이벤트를 발생시키면, Ajax통신이 일어나며, 이때 클라이언트가 이런 정보를 파라미터로 넘겨줄것이다.
[Year,Month,Day]
서버는 이 정보에 해당되는 주(Week)에 포함된 모든 GeneralScheduleUnit을 보내주면 된다.

