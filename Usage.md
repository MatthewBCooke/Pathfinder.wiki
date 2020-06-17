### Launching Pathfinder

1. The program can be opened by calling pathfinder.
2. This will open up the GUI window.
![Window Preview](http://snyderlab.com/pathfinder/pathfinder_main.png)
3. You can then select an inividual file or a directory containing files from the File dropdown menu. These files must be Excel files if you are using Ethovision tracking software, and CSV files if you are using Anymaze, Watermaze, or ezTrack software.


### Search Strategy Analysis

1. For search strategy analysis we have multiple options. To set your own strategy parameters, click custom.

2. (Settings) The settings button will spawn a parameters panel

![settings parameters](http://snyderlab.com/pathfinder/settings.jpg)

3. In the custom parameters pane, you can select and deselect any of the search strategies. Deselecting Strategies will remove them from consideration. You can also define the cutoff values for each strategy. See https://github.com/MatthewBCooke/Pathfinder/wiki/Description-of-Parameters for detailed description of parameters

4. Once you have chosen your parameters, be sure to select your tracking software. Ethovision, Anymaze, ezTrack and Watermaze are currently supported. 

5. You may then alter the main values to suit your data. Platform position, pool centre, and pool diameter can be automatically calculated for groups of trials using one constant platform location. For all other data you must manually define these values (Example: `Platform Position (x,y) | 6.53,-17.3`).

6. There are 3 checkboxes above the **Calculate** button. The first, *Scale Values* is used to automatically scale the default values in an attempt to better match your data. This uses the Pixels/cm and the pool diameter to determine a constant C with which to multiply some parameters. (*Note: If you are using custom values, it is best to disable scaling*) The two other checkboxes enable manual categorization. Manual categorization can be used for trials in which our algorithm was unable to make a determination (**Manual categorization for uncategorized trials**) or for all trials (**Manual categorization for all trials**). 

![manual categorization](http://snyderlab.com/pathfinder/manual.jpg)

7. Once you are satisfied with your parameters, click calculate. This will begin the process of determining search strategies for the trials. Once calculation is complete you will be shown a display of the results.

![display](http://snyderlab.com/pathfinder/output.jpg)

8. Your results will be saved as a `.csv` file with whatever name was chosen in the *Output File* field. You will also receive a log file of the excecution, and any generated paths saved in your present working directory.

### Heatmaps

![Heatmap parameters](http://snyderlab.com/pathfinder/heatmapparams.jpg)

1. The parameters panel lets you tailor the output to your needs:

    1. Grid size. This roughly translates into how many bins to put the data in. For more information on grid size see matplotlib documentation: http://matplotlib.org/devdocs/api/_as_gen/matplotlib.axes.Axes.hexbin.html

    2. Maximum Value. This will allow you to change at which value the points in the heatmap will become their most saturated (dark red). Setting 'Auto' will dynamically assign the maximum value to be equal to the value of the maximum grid.


    3. Day: A day or range of days to use for calculating the heatmaps. (E.g. 1 or 3-6 or All)

    4. Trial: A trial or range of trials on the above selected days. (E.g. All or 1-4 or 2)

2. You can then click generate, and our software will plot a heatmap of your trial data.

![heatmap display](http://snyderlab.com/pathfinder/heatmap.jpg)


### Multiple ROI

![ROI](http://snyderlab.com/pathfinder/pathfinder_addROI.png)

1. You can use the 'Add Goal...' button to add an unlimited number of goal locations or regions of interest. The will allow Pathfinder to calculate relative to each position.

### Defining Software

Defining software allows Pathfinder to accept data from CSV or Excel that we haven't yet added support for. This works by prompting the user to select a sample file, and by selecting relevant cells, instructs Pathfinder where to look when dealing with the dataset. 

![ROI](http://snyderlab.com/pathfinder/pathfinder_define.png)

1. You can use the "Define.." button if Pathfinder is unable to read your software files.

2. Click on the Define button on the main View pane and a popup will appear. Select a sample file that is the same format as your dataset.

3. A window will open asking you to select a sample file from your dataset.
    1. You will then select the appropriate X, Y, and Time columns in your sample file.