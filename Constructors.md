Constructors folder contains bash files for manipulating grib files and setting them to the proper configuration to be easy accessed by Metview plot and image production python scripts.

ECMWF is the directory that accepts grib files from (ECMWF) European Centre for Medium-Range Weather Forecasts. These files are first processed by split_gribs.sh bash script. It reads grib file's data and splits grib files according model run and date. Creates date folder and inside it creates the folder of the run name (0000 or 1200).
![image](https://user-images.githubusercontent.com/64424891/209717843-a173a3e5-9bc6-422d-94ab-c663f16e39c7.png)

Inside RUN folder are created the directories containing grib files 
![image](https://user-images.githubusercontent.com/64424891/209714254-1a97da9c-142c-474f-b4e6-c39d50a85381.png)
named according to grib variable names.
![image](https://user-images.githubusercontent.com/64424891/209714537-54e768b8-e388-4021-9134-48f50e9d15c1.png)
If the variable has more geopotential heights
![image](https://user-images.githubusercontent.com/64424891/209714657-d54e0f1a-f6d0-4f16-9f4b-ac4998fe713c.png)
every folder contains a grib file with the datasets of all 3 hour steps in specific geopotential height.

After splitting process the file is stored in input_db directory, inside sub-directory of date and run.

When all grib files are processed and stored in input_db, the watchdog.sh bash file starts merging splited files.
watchdog waits until finds in input_db - date - run subfolder the expected number of files that we have configured in global_variables.cfg file (number of files we get from ECMWF run) and checks if date run is written in processes.log. 

