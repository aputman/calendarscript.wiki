# What are settings?

Settings just allow users to change the way they format information
inside of the DSL. There are currently two settings that users can
change; these are time and date representations. 

## What current settings are available

Currently users can change the time and date formats that they use in their RCal script. 
These settings are ```time-format``` and ```date-format```. They are defined further on 
in this page. 

# How to define settings

Settings are optional. If used, they are placed above the calendar. Here is an example:

``` 
settings { 
    ...
}

calendar example-cal {
    ...
}
```

As you can see, each setting the user wants to change just goes inside the top settings 
container in the example. Actually defining settings is just as easy, the format is as
follows:

```
setting-name: "setting-value"
```

more concretely,

```
date-format: "MM/dd/yyyy"
```

You just put the setting name, then a colon, then the value that you want to give that setting.
It is important to remember and include the quotation marks around the value that you want to 
use for a setting. 

For multiple settings, just put one right after another, separating each with a comma:

```
settings {
   setting1: "value1",
   setting2: "value2",
   setting3: "value3"
}
```

# Time and Date Format Settings

Time and Date formats are defined by the Java SimpleDateFormat format. To see different ways you can
define your dates and times, [look at its documentation](http://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html).

The current defaults for each settings are as follow:

```
date-format: "MM/dd/yyyy" // Example: 1/12/2015
time-format: "hh:mma"     // Example: 9:45pm
```

## Date-Format

The basics for the date format is that you have to give the month, day and year of the date. ```MM``` 
represents the month, ```dd``` represents the day, and ```yyyy``` represents the year. You can put these
in any order which any characters separating them (except for a quotation mark). 

## Time-Format

The basics for the time format is that you have to give the hour and the minute. am/pm is optional, but 
required if you want a 12-hour clock. ```hh``` represents the hour, ```mm``` represents the minute, and ```a```
represents am/pm. You can put these in any order which any characters separating them (except for a quotation mark). 
