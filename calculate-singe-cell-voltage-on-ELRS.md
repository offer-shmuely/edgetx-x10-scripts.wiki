On ELRS (or other single voltage telemetry), 
when flying models with different battery (I fly 3 3/4//5/6/12 cells)
some pilots (me) can not remember the correct value that require landing.

I wrote a special script that will calculate the voltage of a single cell,  (similar to what I did in the BattAnalog widget)
and send this value as a telemetry value named "cell"

this is the script:
https://github.com/offer-shmuely/edgetx-x10-scripts/tree/main/SCRIPTS/MIXES


to use it:
copy the script to /SCRIPTS/MIXES folder

on the model, enable custom-scripts
![image](https://github.com/user-attachments/assets/05ffc12f-8bae-43db-8fa6-d34ddb2680e7)

![image](https://github.com/user-attachments/assets/2bf0548f-73c0-465d-8f48-4687aacd90cb)

and then select it here
![image](https://github.com/user-attachments/assets/1047a357-3f54-4701-96a9-a8692e0de0bf)

then go to the telemetry page and press "discover now"
you will see new sensor called cell, 
![image](https://github.com/user-attachments/assets/79db0f1b-6037-42f9-842d-4b1aee4aacd9)


then you can add a logical switch that let you know when to land (a good value for lipo will be 3.6v)
![image](https://github.com/user-attachments/assets/97c41d4a-977f-4786-8164-2b2feacad460)


select the source voltage on BatSrc
3s/6s = 0 --> auto detection (not very reliable)
preferably set in the 3s/6s the number of cells


![image](https://github.com/user-attachments/assets/de81289d-02a3-4cd2-a07e-21ac5728db54)

