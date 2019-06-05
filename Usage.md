### Launching Pathfinder

1. The program can be opened by calling pathfinder.
2. This will open up the GUI window.
![GUI IMAGE](https://camo.githubusercontent.com/950047053156e6633fd5758a5a8a26f61b27bf16/68747470733a2f2f692e6779617a6f2e636f6d2f38363965393666313966656531326439346434343235333536303766383834652e706e67)
3. You can then select an inividual file or a directory containing files from the File dropdown menu. These files must be Excel files if you are using Ethovision tracking software, and CSV files if you are using Anymaze, Watermaze, or ezTrack software.


### Search Strategy Analysis

1. For search strategy analysis we have multiple options. To use predefined values from either Snyder et el., 2017, Ruediger et al., 2012, or Gathe et al., 2009 click their respecive buttons. To set your own strategy parameters, click custom.

2. (Custom) The custom button will spawn a parameters panel

![custom parameters](https://i.gyazo.com/f7a34522b4d4bcab1bc1746c0218767b.png)

3. In the custom parameters pane, you can select and deselect any of the search strategies. Deselecting Strategies will remove them from consideration. You can also define the cutoff values for each strategy. For definitions of these values see Snyder et al., 2017.

4. Once you have chosen your parameters, be sure to select your tracking software. Ethovision, Anymaze, and Watermaze are currently supported. (*Note: Anymaze and Watermaze are currently in beta -- not all features are available*)

5. You may then alter the main values to suit your data. Platform position, pool centre, and pool diameter can be automatically calculated for groups of non-probe trials tracked in Ethovision. For all other data you must manually define these values (Example: `Platform Position (x,y) | 6.53,-17.3`). Old platform position is only used when Perseverance is chosen in the Custom parameters pane. For more in-depth explanations of these values, see Snyder et al., 2017.

6. There are 3 checkboxes above the **Calculate** button. The first, *Scale Values* is used to automatically scale the default values in an attempt to better match your data. This uses the Pixels/cm and the pool diameter to determine a constant C with which to multiply some parameters. (*Note: If you are using custom values, it is best to disable scaling*) The two other checkboxes enable manual categorization. Manual categorization can be used for trials in which our algorithm was unable to make a determination (**Manual categorization for uncategorized trials**) or for all trials (**Manual categorization for all trials**). 

![manual categorization](https://i.gyazo.com/a394b4f18e693cb26f996cca27feac16.png)

7. Once you are satisfied with your parameters, click calculate. This will begin the process of determining search strategies for the trials. Once calculation is complete you will be shown a display of the results.

![csv display](https://i.gyazo.com/d3c918f27785d3a8b910fd870fd18387.png)

8. Your results will be saved as a `.csv` file with whatever name was chosen in the *Output File* field. You will also receive a log file of the excecution, and any generated paths saved in your present working directory.

![Heatmap parameters](https://i.gyazo.com/e4dfcb87078433f276d785431af3bf96.png)

3. The parameters panel lets you tailor the output to your needs:

    1. Grid size. This roughly translates into how many bins to put the data in. For more information on grid size see matplotlib documentation: http://matplotlib.org/devdocs/api/_as_gen/matplotlib.axes.Axes.hexbin.html

    2. Maximum Value. This will allow you to change at which value the points in the heatmap will become their most saturated (dark red). Setting 'Auto' will dynamically assign the maximum value to be equal to the value of the maximum grid.

    3. Dynamic Parameters. Our dynamic parameter display will appear if you are using Ethovision. This display allows you to tick the boxes of which labels you would like to consider. Example: `(X) Genotype | WT` will only calculate heatmaps from trials with WT genotype animals.

4. You can then click generate, and our software will plot a heatmap of your trial data.

![heatmap display](https://i.gyazo.com/38211dd9a8add907ffa6b955adf3058e.png)
