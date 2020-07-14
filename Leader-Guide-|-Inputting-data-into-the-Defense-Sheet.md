The Defense sheet utilizes some of the potential of the Reports+ sheet to provide a detailed breakdown of all attacks incoming to your alliance.
This guide is supposed to be used by the Leader, Officers, or whoever else has edit permission to the sheet. If you're a member, read the Member Guide

# The Sheet

First, make a copy of the sheet, available in [this link](https://docs.google.com/spreadsheets/d/1nHYiHZ_ci2oYnONZheHmt0oKSO-wm-gfOkRuT1DdMZg/edit?usp=sharing).

In the first tab, there'll be some buttons the users can use to get around the sheet quicker. The places where you'll be entering the data are highlighted below in a red box:

![](https://i.imgur.com/N07B14b.png)

# Inputting data

The sheet needs three different files to be input for it to fully work:
1. Member City Data (can be updated every few days or so)
2. Incoming attacks data (has to be updated as often as needed)
3. Reinforcements data (has to be updated along with the incoming attacks data)

## Member City Data

Used to get info such as city temple level, if it is a castle, or if it is in water.

1. Open the CoTG Overview. Select `My Alliance`, then go to `Member Cities`, and click `CSV` to download the file.

![](https://i.imgur.com/I9lyysH.png)

2. In the sheet intro tab, click the `City Data` button. It'll take you to the `Raw City Data` tab.

![](https://i.imgur.com/rXbbO1P.png)

3. Select the first row of the first column, then go to `File > Import`. Upload the file you just downloaded, then in the dialog that pops up, mark "Replace Current Sheet". Click `Import Data`.

![](https://i.imgur.com/j5eBkIk.png)

Your city data should now be ready.

## Incoming Attacks Data

1. Open the CoTG Overview. Select `Attacks`, then go to `Incoming Attacks`, and click `CSV - Full Attacks` to download the incomings file.

![](https://i.imgur.com/kbWn60m.png)

2. In the sheet intro tab, click the `Incomings` button. It'll take you to the `Raw Incoming Data` tab.

![](https://i.imgur.com/VzfcqHP.png)

3. Select the first row of the first column, then go to `File > Import`. Upload the file you just downloaded, then in the dialog that pops up, mark "Replace Current Sheet". Click `Import Data`. (same as the city data)

4. After the file has been imported, press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>1</kbd> to trigger a macro that'll summarize all the attacks in all cities, sort by player and cap%. You'll need to authorize the macro the first time you run it.

Your Incomings data should now be ready.

## Reinforcements data

You'll need daveLou's Reinforcement Yank script for this part. Set it up as instructed in the script (don't forget to change the variables for server time)

1. Open the CoTG Overview. Select `Attacks`, then click `Reinforcements Summary` to download the reinforcements file.

![](https://i.imgur.com/22G1BUc.png)

2. In the sheet intro tab, click the `Reinforcements` button. It'll take you to the `Raw Reinforcements Data` tab.

![](https://i.imgur.com/eVag899.png)

3. Select the first row of the first column, then go to `File > Import`. Upload the file you just downloaded, then in the dialog that pops up, mark "Replace Current Sheet". Click `Import Data`. (same as the city data)

Your Reinforcements data should now be ready.

# Setting up

Now that you've input the data, you may want to set up the sheet so that members can browse through it more easily. Check out [this page](https://github.com/aricneto/reportsplus/wiki/Leader-Guide-%7C-Setting-up-the-Defense-Sheet) for details.