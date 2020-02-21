Modelling a week is simple.  Here is the model of Bob's working week:

    // Create Week object
    var week = new WorkingWeek.Week();

    // Create shifts on Monday
    week.addShift(WorkingWeek.DayOfWeek.Monday, 9, 30, 0, 0, new WorkingWeek.TimeSpan(0, 3, 0, 0, 0));
    week.addShift(WorkingWeek.DayOfWeek.Monday, 13, 30, 0, 0, new WorkingWeek.TimeSpan(0, 4, 0, 0, 0));

    // Create shifts on Tuesday
    week.addShift(WorkingWeek.DayOfWeek.Tuesday, 9, 30, 0, 0, new WorkingWeek.TimeSpan(0, 3, 0, 0, 0));
    week.addShift(WorkingWeek.DayOfWeek.Tuesday, 13, 30, 0, 0, new WorkingWeek.TimeSpan(0, 4, 0, 0, 0));

    // Create shifts on Wednesday
    week.addShift(WorkingWeek.DayOfWeek.Wednesday, 9, 30, 0, 0, new WorkingWeek.TimeSpan(0, 3, 0, 0, 0));
    week.addShift(WorkingWeek.DayOfWeek.Wednesday, 13, 30, 0, 0, new WorkingWeek.TimeSpan(0, 4, 0, 0, 0));

    // Create shifts on Thursday
    week.addShift(WorkingWeek.DayOfWeek.Thursday, 9, 30, 0, 0, new WorkingWeek.TimeSpan(0, 2, 30, 0, 0));

    // Create shifts on Friday
    week.addShift(WorkingWeek.DayOfWeek.Friday, 14, 30, 0, 0, new WorkingWeek.TimeSpan(0, 2, 0, 0, 0));

We have successfully modelled Bob's working week.

[Using the Model](using-the-model)