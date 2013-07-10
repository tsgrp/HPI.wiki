Date formatting has made it to HPI 2.1!

Here is the call to the formatter:

`app.context.dateService.getFormattedDate(dates, format);`

The date formatter itself assumes that the date(s) sent to it are in an int or int array, all in ISO format. If a single date is passed in, then a single formatted date is returned. If an array of dates is passed in, an array of formatted dates is returned.

Current supported formats are "usaStandard" and "euroStandard". You can either pass the format into the function call, or set your default preference in the Application Config. If no format string is passed into the getFormattedDate() call, then it defaults to your preference in Application config.

Formats:
* USA Standard: Day, Month Date, Year (Wednesday, July 10, 2013)
* Euro Standard: Date-MMM-Year (10-JUL-2013)