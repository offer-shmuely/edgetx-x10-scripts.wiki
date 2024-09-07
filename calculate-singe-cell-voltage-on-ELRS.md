On ELRS (or other single voltage telemetry), 

when flying models with different battery (I fly 3/4//5/6/12 cells).

some pilots (me) can not remember the correct total voltage that require landing.

I wrote a special script that will calculate the voltage of a single cell,  (similar to what I did in the `BattAnalog` widget)
and send this value as a telemetry value named "`cell`"

this is the script:
https://github.com/offer-shmuely/edgetx-x10-scripts/tree/main/SCRIPTS/MIXES


to use it:
copy the script to /SCRIPTS/MIXES folder

in the custom-script page (you will need to enable it) select the "`cell`" script

![image](https://github.com/user-attachments/assets/1047a357-3f54-4701-96a9-a8692e0de0bf)

select the source voltage on `BatSrc `(usually `RxBat`_)

select number of cells 
* 0 --> auto detection (not very reliable if battery sag)
* 3 --> 3s
* 4 --> 4s
* 5 --> 5s
* 6 --> 6s

![image](https://github.com/user-attachments/assets/1c9340f6-9f6e-4412-9072-3ff47f261ce1)



go to the telemetry page and press "`discover now`"

you will see new sensor called `cell` & `cell#` 

![image](https://github.com/user-attachments/assets/79db0f1b-6037-42f9-842d-4b1aee4aacd9)


now you can add a logical switch that let you know when to land (a good value for lipo will be 3.6v)

![image](https://github.com/user-attachments/assets/97c41d4a-977f-4786-8164-2b2feacad460)


