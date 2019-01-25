There is a list of known issues with etags which will (hopefully) be fixed sometime in the future.

```
-Issue 1-
Problem : Clock doesn't reflect compiler time and seems to be lagging behind by a few minutes
Solution:
1. go into Tools>Board and select any board from there that's not ETAG
2. press the Verify button on top left (looks like a check mark)
3. repeat step 1 but select ETAG RFID
4. repeat step 2
Now you can either set the time from the Serial Monitor,
or by reuploading the ETAG code (assuming SET_TIME_ON_COMPILE is set to 1).
This is a common problem with Arduino IDE as it caches the last time you compiled the firmware
and saves the time in said cache. Above is the easiest way to overwrite cache.

-Issue 2-
Problem : No board ID found, data is stored in 0DATA.txt on SD Card
Solution: Set the ID from Serial Monitor

-Issue 3-
Problem : Flash memory doesn't initialize properly and there is no board ID found in flash
Solution: Turn it off and on. If that doesn't help - there is something funky going on

-Issue 4-
Problem : The menu looks completely different from the normal options
Solution: Make sure the ETAG has the most up-to-date code (from stable branch!)

-Issue 5-
Problem : RTC failed to update
Solution: Try switching out the battery