**in branch ws/schema database should be ready to accept data from csep.** <br>
_next step:_ write scripts to extract, transfer, and load data from csep-nz into this database schema. 

notes (possible changes to schema): 
   1. make join table for datetimes. 
        * advantages: could define a 'master' set of dates for csep1 decided on by the science groups. there are two types of dates: the date the forecast/evaluation provide rates/evaluations for, and the date the forecast/evaluation would be run. makes sense to have a "master" list of date-times that define the csep1 dataset. i will bring up the idea of 'master' datelist and forecast/evaluation list on the CSEP call next wednesday.
        * disadvantages: shifts the focus from enumerating the csep system to defining the present/missing forecasts and evaluations that make up the csep1 data.
   2. add dispatcher command line arguments to schema
       * dispatcher script (\*.tcsh) might be difficult to track down, because the association problem is not straight-forward. can easy find the dispatcher commands used to generate a forecast, but not necessarily the (\*.tcsh) used to launch it. this could be used to help reprocess old forecasts.
   3. catalog data source: not apparent for a given forecast, but seems to be defined in $CENTERCODE/TestingCenterConfiguration using a Python file. i presume this database will also be used to help guide preprocessing, so how do we handle the data files for missing forecasts? share from other forecasts in same group on same day? use different data source?
   4. how do we solve the backward association problem? say we have an archived forecast file, how can we find the 
      associated meta data?  **answer**: meta data files exist alongside forecasts in the archive directory, and 
      the runtime directory is listed as a command line argument of the dispatcher script. possible gotcha: the 
      file paths have changed due to symbolic link updates. can work with john yu to resolve some of these issues.
    5. normalize forecast and evaluation tables.
        * separate "meta" data from forecast file so that expected forecast results can be populated first before 
          filling out the associated meta data.