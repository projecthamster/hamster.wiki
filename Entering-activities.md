## aka: Raw fact parsing


**Draft proposal - 2019-09-07**

This is a proposal for revising the parsing of raw fact strings. For discussion see issue [#438](https://github.com/projecthamster/hamster/issues/438).

The aim is to provide uniform parsing of input data from the CLI and the GUI "Add activity" and "Edit activity" widgets [as well as the Gnome shell plugin ???].

This proposal also aims to provide reasonable consistency with current practice and to provide a good balance between convenience and safety.

> **Note**: Some aspects of time entry depend on the hamster tracking setting (i.e. "New day starts at", default 05:30, day-start for brevity). This setting allows activities performed in the wee hours of the night to be considered as part of the previous `hamster day` for display and statistics. Setting this to 00:00 will result in assigning all activities to the calendar date of their starting time.

**Raw input format for activities**

`[start_time [end_time]] activity name[@category[, description] [#tag1] ... [#tagn]]`

**Start_time or end_time options:**

1.  `yyyy-mm-dd*HH:MM` - as per datetime.fromisoformat()
 * the `*` can be any character (eg. blank, 't', 'T', '_')
 * must convert to a valid datetime object

2. `HH[:|.]MM` - four digits, possibly without any separator
 * must be in range 00:00 to 23:59

3. `-n[n[n]]` - minutes in the past (range -1 to -999)

**Guidelines**

1. When `date` and `time` are given explicitly together, e.g. `2019-09-01 02:00`, they refer to local time (the same as on the desktop wall clock), as in hamster-cli.

2. When a date is not provided in the input line but rather the day is selected separately, as with the GIU timeline arrows, then it means "hamster day" (that by default starts at 05:30). This way the activity will appear in exactly this selected day when displayed by the overview, hamster list, hamster search, etc.

3. When an absolute start `time` is specified without a date, e.g. 00:15 or 12:34, the start date is set as follows: 
   ```python
   if start_time < day_start and current_time >= day_start:
       start_date = tomorrow
   else:
       start_date = today
   ```

4. When an absolute end `time` is specified without a date, the end date is set to the start date unless the end time is less than the start time, in which case the end date is set to the day after the start date. In this way negative time intervals are avoided.

5. When a relative time is specified (option 3 above) the time stamp is calculated as a difference in minutes from the current local time. Again, if the end time is specified, it must be later than the start time.

6. When no start time is specified, an existing ongoing task is stopped and a new ongoing task is created starting at the current local time.

7. For maximum flexibility in data entry, creation of both past and future activities is allowed. Creation of overlapping activities is described on the Help page "Splitting activities" and is currently under review (see [#396](https://github.com/projecthamster/hamster/issues/396)).
