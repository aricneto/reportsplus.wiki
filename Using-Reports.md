**aricneto's Reports+** adds new features and calculations to CoTG scouting reports.

# Installing the extension

To start, install the [TamperMonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en) extension for Chrome (or [Firefox](https://addons.mozilla.org/en-US/firefox/addon/tampermonkey/)).

Install the Reports+ extension [here](https://greasyfork.org/en/scripts/405698-aricneto-s-report) by clicking "Install this script", then clicking "Install" on the dialog that pops up

![](https://i.imgur.com/JnCKEaK.png)

# Using the extension

Log in to CoTG, then open any Scout report (has to be a scout report, specifically).

A new button appear besides the "Next" button, called "Copy Report".

![](https://i.imgur.com/eodEK7f.png)

Upon clicking it, a long, unformatted string will be copied into your *clipboard*. Once you paste it somewhere <kbd>Ctrl</kbd> + <kbd>V</kbd>, it'll look something like this:

```
START,15:59:23 19/06,Successful,Successful,Successful,Successful,KravMaga,Alexander V,C42,248,420,Par,City of Par,C42,249,418,26100,5850,11360,5868,6,5,2,2,,3,5,1,3,5,4,1,,,,,,,,,,,,,,,,,,,,,,1,5,33,16,,,,,,,,,,,,,,,,,decdae9e3c11af8b,END
```

This string will be used to enter data into the sheet.

# Using the sheet

Make a copy of the [Reports+ sheet](https://docs.google.com/spreadsheets/d/1fE8rhLGQgPrre_rOzgi6eU1sotcDk2ZIHcHTuy5LVtA/edit#gid=1146937485) on Google Drive. Make it editable only by your alliance.

## Sheets
There are four tabs below the sheet:

![](https://i.imgur.com/mPgVI6A.png)

* The **Intro** tab is an introduction to the sheet.
* The **Scout Report** tab is where you'll find all the info from supplied scout reports, nicely formatted and able to be filtered.
* The **Scout Analysis** tab takes the data from scout reports and extrapolates it, using some calculations and assumptions to find out things like max TS, troop enlist speed %, food/h, etc. The data in this tab may not be entirely correct, but can be used to make an estimate of the enemy's actual power.
* The **Raw Data** tab is where you'll actually be entering the data copied previously

## Entering data

Open the Raw Data sheet. You should see something like this:  
![](https://i.imgur.com/cBWuE6X.png)

Select an open cell in the column labeled "Paste Here" (beside the **red line**):  
![](https://i.imgur.com/pwgGD8x.png)

Paste <kbd>Ctrl</kbd> + <kbd>V</kbd> the report you copied previously on the cell:  
![](https://i.imgur.com/wkT4RcO.png)

On the little clipboard menu that opens, select "Split text to Columns":  
![](https://i.imgur.com/VpBbl3A.png)

If that menu doesn't appear, select the cell, then go to Data > Split Text to Columns

Your data should now be organized into each cell:  
![](https://i.imgur.com/yotOW71.png)

Fill up the three spaces to the left of the red line with extra info, if needed:  
![](https://i.imgur.com/Lia6B4y.png)

Your data is now ready to be read, and no other user input is needed.

## Examining data

### Scout Reports

Select the "Scout Reports" tab.  
The data you just entered is now formatted and evenly presented:  
![](https://i.imgur.com/OMgtBQC.png)

You can see basic information about the scouting, the report code, build levels for military buildings, and troop number per unit.

### Scout Analysis

Select the "Scout Analysis" tab.  
The data you entered is extrapolated through a series of calculations, giving you an approximation of various things like troop enlisment speed %, Max TS capacity, food/h and more:  
![](https://i.imgur.com/CoVgNnY.png)

Hover over each column name to get more detail about each calculation.

## Filtering data

If you want to, see information only from a specific continent, or only from castles or water cities, use the filters on the top-left of the page:  
![](https://i.imgur.com/wVYi0uW.png)
