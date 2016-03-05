# Overview
Most pull requests will be to add or change a single JSON file that defines the URL of a geospatial data source, and how to transform that source data into GeoJSON format. Reviewing a data pull request for this project involves three stages:  (1) reviewing the request manually to retrieve the name of the JSON file to process, (2) executing the python script that builds the GeoJSON file from the original source data noted in the JSON file, and (3) reviewing the output.

This repository contains both code and data. Because the code in the pull request’s branch may be out of date, the code from the master branch must be used when attempting to build the file.

# Prerequisites
* Clone the OpenHuntingData repository and ensure that its submodules are up-to-date (git pull | git submodule init | git submodule update). The submodules contain the copy of the python code that you will run.

# Choose a Data Pull Request to Review
* Go to the list of pull requests at https://github.com/OpenBounds/OpenHuntingData/pulls
* Select a pull request to review

Note: There are some automated tests that run on each pull request. If a request hasn’t passed these preliminary tests (as indicated by a red “x” in the list of pull requests), do not proceed further. Choose a different request that has passed the tests (as indicated by a green checkmark).

# Clone the Associated Branch

* Clone or checkout the branch the pull request is coming from. You’ll find this information at the end of the line that appears directly below the pull request’s title. For example, the requesting branch in the following line would be “backpkr1:add-US-TN-all”:

       ```
       backpkr1  wants to merge 1 commit into OpenBounds:master from backpkr1:add-US-TN-all
       ```

    The Git command to clone the branch for this pull request (over SSH) would be:

       ```
       git clone git@github.com:backpkr1/OpenHuntingData.git --branch add-US-TN-all
       ```
    When cloning via HTTPS, use the URL associated with the requesting user’s forked repository:

       ```
       git clone https://github.com/backpkr1/OpenHuntingData.git --branch add-US-TN-all
       ```

* Most requests will come from one of these two forks:

    * https://github.com/backpkr1/OpenHuntingData.git 
    * https://github.com/kdough03/OpenHuntingData.git 

# Stage 1: Retrieve the Name of the JSON File to Process
* Identify the JSON file the pull request is trying to add. You can find this information at the end of the pull request’s name. For example, for the request named “add US/TN/all.json,” the name of the file it is requesting to add is “all.json.”

# Stage 2: Execute the Python Script that Builds the GeoJSON File

* Navigate to the directory containing your working code from the master branch (`cd OpenHuntingData`)
* Run the python process script on the pull request’s JSON file. The first argument to the script is the path to the JSON file it will process. The second argument is the directory to which the output should be written (for this project, the output directory is “generated”).
    
    ```
    python ./scripts/process.py /path/to/pull/request/sources/US/TN/all.json generated
    ```
You should see the following code when a file processes correctly:

    ```
Downloading http://fwp.mt.gov/gisData/shapefiles/huntDistrictsAntelope2014.zip
INFO:requests.packages.urllib3.connectionpool:Starting new HTTP connection (1): fwp.mt.gov
Reading huntDistrictsAntelope2014.zip
Done. Processed to generated/US/MT/antelope.geojson
   ```

# Potential Processing Errors

* There are several classes of potential errors:
    * The URL for the source data is invalid because it was entered incorrectly.
    * The ID or name field was not specified in the pull request.    
    * File not found error. These errors have three possible causes:
        1. The URL was a temporary URL generated for the original user, and has since expired.
        2. The URL was entered incorrectly.
        3. The file has moved, or is defunct.
    * The file was downloaded, but could not be opened. There are several possible reasons for receiving this error.
        1. The original data source's file type is not supported.
        2. The file does not have correct georeferencing.
        3. There were multiple files in the download, and the file to open was not specified. This error will display as “Exception: found multiple files in zip file”.
            * To correct this error, specify the name of the shapefile to open in the JSON file.
                * Review the JSON code shown on the GitHub page for the pull request, under the "Files Changed" tab.
                * Copy the URL listed there.
                * Visit the URL in your browser and download the data manually. 
                * Unzip the data and review the shapefiles included in your GIS program to determine which one should be used.
                * Add the following sample code to the second line of the JSON file:
                    
                    ```
                    “filenameInZip” : “FilenameOfShapefileToUse”, 
                    ```
                * Attempt to re-run the python code

* If there was a processing error you are unable to fix, document it by adding a comment to the pull request page.

# Stage 3: Review the Output

* Open the output file in the GIS program of your choice, and check the data for errors.
    1. Ensure that features have the correct attributes (ID and name fields for hunt districts or game management units).
    2. Ensure that features are in their correct locations by superimposing them on a base map. If the georeferencing in the source file was incorrect, they could display in the wrong locations.

# Merge the Pull Request

* After completing all of the above steps successfully, merge the pull request.
