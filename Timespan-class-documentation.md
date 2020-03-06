## timespan class

### Constructor
```c++
timespan(int days, int hours=0, int minutes=0, int seconds=0);
```

### Available methods
```c++
int get_days();
int get_hours();
int get_minutes();
int get_seconds();
int get_total_hours();
int get_total_minutes();
int get_total_seconds();
```	

### Supported operators

| Operator | Quick description | Example |
| --- | --- | --- |
| < | Less operator | timespan ts1(3, 2, 1, 0);<br>timespan ts2(3, 2, 0, 0);<br>assert(ts2 < ts1); |
| <= | Less equal operator | assert(ts2 <= ts1);<br>ts1 = timespan(4, 3, 2, 1);<br>ts2 = timespan(4, 3, 2, 1); |
| > | Greater operator | timespan ts1(3, 2, 1, 0);<br>timespan ts2(3, 2, 0, 0);<br>assert(ts1 > ts2); |
| >= | Greater equal operator | ts1 = timespan(4, 3, 2, 1);<br>ts2 = timespan(4, 3, 2, 1);<br>assert(ts2 >= ts1); |
| == | Equality operator | assert(timespan(1, 2, 3, 4) == timespan(1, 2, 3, 4)); |
| != | Inequality operator | assert(timespan(1, 2, 3, 4) != timespan(1, 2, 3, 3)); |