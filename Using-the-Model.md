Using the model to ask useful questions is similarly very easy.  For example, we can determine if Bob works on a Saturday:

    // Does Bob work on Saturdays?
    if (week.isWorking(WorkingWeek.DayOfWeek.Saturday)) {
        alert("Bob works on Saturday");
    } else {
        alert("Bob does not work on Saturday");
    }

We can check if Bob will work on 2nd September 2010 at 10:30:

    // Will Bob work on 20100902 at 10:30? (note JS months are 0-based,
    // whilst days are 1-based.  There's nothing like consistency!)
    if (week.isWorking(new Date(2010, 8, 2, 10, 30, 0, 0)) {
        alert("Bob works on 20100902");
    } else {
        alert("Bob does not work on 20100902");
}

We can list all of the shifts Bob will work in September 2010:

    var date = new Date(2010, 8, 1, 0, 0, 0, 0);
    var endDate = new Date(2010, 9, 1, 0, 0, 0, 0);

    while (date < endDate) {
        var shift = week.getNextShift(date);
        date = shift.getEndTime();
        
        if (date < endDate) {
            alert(shift.getStartTime());
        }
    }

We can find the number of hours Bob works each week:

    // Get Bob's weekly hours
    alert(week.getDuration().getTotalHours());

If Bob is given a 30-hour job to do on 7th July 2010, at 9:30, we can determine when he should have finished:

    // When will Bob finish his task?
    alert(week.dateAdd(new Date(2010, 6, 7, 9, 30, 0, 0), new WorkingWeek.TimeSpan(0, 30, 0, 0, 0)));

If Bob is currently working on a job, and says he is due to finish by the 1st August 2011, we can tell how many hours he has left to work on it:

    // How many hours has Bob got left to work on his task?
    alert(week.dateDiff(new Date(), new Date(2011, 7, 1, 0, 0, 0, 0)).getTotalHours());