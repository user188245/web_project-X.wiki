##  Ajax통신을 위해 필요한 객체 구조



    ClassName{

      Field0;
      Field1;
      ...

    }



    TimeTable = {
      String t_name; //semester 대신 사용
      List<Lecture> lectureList;
      List<GeneralTimeUnit> exceptionalSchduleList;
      Date t_date;
      Week t_week;
    }

    GeneralTimeUnit = {
      String gt_name;
      Date date;
      String location;
    }

    Lecture = {
      String lec_name;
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
    }

