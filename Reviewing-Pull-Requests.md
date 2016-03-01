# Overview
Most pull requests that come in will be to add or change a single .json file that defines source data file and how to transform it. There are 2 stages of reviewing the json file, looking at it, and then attempting to build the file.

This repository contains both code and data, but the code in the pull request may be out of date, so the code from the master branch must be used when attempting to build the file.

# Prerequisites
* Clone the OpenHuntingData repository and make sure submodules are up to date. This will be the copy of the code that you will run.

# Reviewing a data pull request
* Go to pull requests page https://github.com/OpenBounds/OpenHuntingData/pulls
* Select a pull request to review
* There are some automated tests that run on the pull request, if the tests have not passed, dont proceed with further steps.
* Clone or checkout the the branch the pull request is coming from
    Under the title of the pull request there is a line listing where the request is coming from. Example:

       ```
       backpkr1  wants to merge 1 commit into OpenBounds:master from backpkr1:add-US-TN-all
       ```

    For this request the git command would be

       ```
       git clone git@github.com:backpkr1/OpenHuntingData.git --branch add-US-TN-all
       ```
* Go into the directory that contains your working code `cd OpenHuntingData`
* Identify the file that the pull request is trying to add, this can be found by selecting the "Files Changed" tab on the issues page.
* Run the process script on the new or changed file. The first argument to the script is the file to process, the second is the directory to write the output to.
    
    ```
    python ./scripts/process.py /path/to/pull/request/sources/US/TN/all.json generated
    ```
* The processing script may return an error. There are several possible classes of errors:
    * URL is invalid because it was entered incorrectly.
    * File not found, this has 3 possible causes:
        1. The URL was a temporary URL generated for the user, and it expired
        2. The URL was entered incorrectly.
        3. The file has moved, or is gone.
    * The file was downloaded, but could not be opened. Possible causes:
        1. The file is not a supported file type.
        2. There were multiple files in the download, and the file to open was not specified.
        3. The file does not have correct georeferencing.

* If there was an error processing, document it on the pull request page.

* Example output for a file that processed correctly:

    ```
Downloading http://fwp.mt.gov/gisData/shapefiles/huntDistrictsAntelope2014.zip
INFO:requests.packages.urllib3.connectionpool:Starting new HTTP connection (1): fwp.mt.gov
Reading huntDistrictsAntelope2014.zip
Done. Processed to generated/US/MT/antelope.geojson
   ```

* Open the output file in your GIS software of choice, and check the output is sane:
    1. Features have correct attributes
    1. Features are in the correct locations by showing them over a base map. If the georeferncing in the source file was wrong, they could be in the wrong place.
