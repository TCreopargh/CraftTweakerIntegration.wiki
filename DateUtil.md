Provides utilities for the [IDate](https://github.com/TCreopargh/CraftTweakerIntegration/wiki/IDate) interface.
## Methods
Method|Description
---|---
static IDate now() | gets an IDate instance that indicates the current time
static IDate fromTimeInMillis(long timeInMillis) | 
static IDate parse(String format, String dateString) | format is a SimpleDateFormat, returns null if the format is wrong
public static int ERA() | Used in IDate methods that require a field
public static int YEAR() | Used in IDate methods that require a field
public static int MONTH() | Used in IDate methods that require a field
public static int WEEK_OF_YEAR() | Used in IDate methods that require a field
public static int WEEK_OF_MONTH() | Used in IDate methods that require a field
public static int DATE() | Used in IDate methods that require a field
public static int DAY_OF_MONTH() | Used in IDate methods that require a field
public static int DAY_OF_YEAR() | Used in IDate methods that require a field
public static int DAY_OF_WEEK() | Used in IDate methods that require a field
public static int DAY_OF_WEEK_IN_MONTH() | Used in IDate methods that require a field
public static int AM_PM() | Used in IDate methods that require a field
public static int HOUR() | Used in IDate methods that require a field
public static int HOUR_OF_DAY() | Used in IDate methods that require a field
public static int MINUTE() | Used in IDate methods that require a field
public static int SECOND() | Used in IDate methods that require a field
public static int MILLISECOND() | Used in IDate methods that require a field
public static int SUNDAY() | Used in DAY_OF_WEEK field
public static int MONDAY() | Used in DAY_OF_WEEK field
public static int TUESDAY() | Used in DAY_OF_WEEK field
public static int WEDNESDAY() | Used in DAY_OF_WEEK field
public static int THURSDAY() | Used in DAY_OF_WEEK field
public static int FRIDAY() | Used in DAY_OF_WEEK field
public static int SATURDAY() | Used in DAY_OF_WEEK field
public static int JANUARY() | Used in MONTH field
public static int FEBRUARY() | Used in MONTH field
public static int MARCH() | Used in MONTH field
public static int APRIL() | Used in MONTH field
public static int MAY() | Used in MONTH field
public static int JUNE() | Used in MONTH field
public static int JULY() | Used in MONTH field
public static int AUGUST() | Used in MONTH field
public static int SEPTEMBER() | Used in MONTH field
public static int OCTOBER() | Used in MONTH field
public static int NOVEMBER() | Used in MONTH field
public static int DECEMBER() | Used in MONTH field
public static int UNDECIMBER() | Used in MONTH field
public static int AM() | Used in AM_PM field
public static int PM() | Used in AM_PM field