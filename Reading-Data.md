All Osmi data (regardless of the test type) takes the form of CSV files with lines like the following:

```
DK001	Constant Stimuli	3	male	78	f101499102049131 a111499102080450 2221499102082881 1111499102085114 0101499102086367	
```

The first row is the ID assigned to the subject, and the second is the test type (either "Constant Stimuli", "Constant Stimuli (random order)" or "Staircase". The third row is the score (specific *to* the test type chosen), the fourth is gender ("male" or "female"), and the fifth is age (integer). The remaining column is the record of the test, which contains information about the timing of doses, their dilutions, as well as the order in which the doses were administered. Taking one of these as an example:

```
 f101499102049131
```

The first character here, the `f`, is a hexadecimal character representing the dilution factor. Each dilution factor n is mapped to n - 1 (in hexadecimal notation). A few examples are:

- f: 15
- e: 14
- d: 13
- a: 10
- 9: 8
- 5: 4

The second character, here the `1`, is the index of the red marker (i.e., the one with the odorant). This is an integer 0 to 2, representing where the marker was, left-to-right, on the Osmi screen. Note that this relies on the fact that it is assumed that test administrators will administer then markers in a certain order based on the order they are displayed on the screen.

The third character, here the `0` indicates which marker the subject has chosen, in the same format as the previous character. **Thus, whether or not the subject guessed correctly on this round may be found by comparing the last two values.**

The remaining characters, `149910204131`, are the date in seconds (UNIX timestamp); the number of seconds since January 1 1970. **By subtracting these timestamps from each other, one may find the number of seconds between each administration of a marker.`