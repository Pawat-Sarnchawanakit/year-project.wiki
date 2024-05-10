# Video Tutorial
[![Tutorial Video](http://img.youtube.com/vi/Bf5rgvpJhC8/0.jpg)](http://www.youtube.com/watch?v=Bf5rgvpJhC8 "Tutorial Video")
# Chart Tab
In the chart tab you will be greeted with a screen that looks like this:  
![Chart Tab](https://github.com/Pawat-Sarnchawanakit/year-project/blob/master/screenshots/chart.png)
The combo box on the right of the "Chart Type" label will allow you to change the type of the chart.  
The input box on the right of the "Highest Count" label will allow you to change the highest count display, e.g. if you type in 10 while using the Histogram chart type, 32 bars will be displayed (not including the "Others" bar)  
The combo box on the right of the "Key" label will allow you to change the "Key" which is what is considered in the chart, for example the histogram will display the frequency of different class names if I choose "ClassName" as the key.  
The show others will show the `Others` bar/section in the histogram/pie chart respectively.  
The Chart Title text box will allow you to change the text at the top.  
The Chart X-Axis Title text box will allow you to change the text at the left.  
The Chart Y-Axis Title text box will allow you to change the text at the bottom.  
### Filters
The filters at the bottom left allows you to add filters, you can add a filter by pressing the "Add Filter" button.  
You may remove the filter by typing '-' in the filter text box which will appear after you press the "Add Filter" button.  
You may type Python script in the textbox to filter that instance, which will be given in the `val` variable.  
E.g. You may filter only instances whose parent's class name is "Workspace" by typing `val.parent and val.parent.class_name == "Workspace"`  
The instance that is included in the chart **MUST PASS ALL FILTERS** in order for it to be displayed.  
### Sources
The sources at the bottom right allows you to select sources which are to be included in the chart.  
By default all sources are selected.  
You may click the check box to toggle whether the source will be included in the chart or not.  
You may add custom sources by putting them in the `data_set` folder and restarting the application.  
The source must be in JSON, see the given sources for examples.  
# Storytelling Tab
The story telling tab tells the user the story of the data such as what depth have the highest number of instances and what class they are as well as its distribution, the correlation between class name and name, and the distribution of the length of the name.  
![Storytelling Tab](https://github.com/Pawat-Sarnchawanakit/year-project/blob/master/screenshots/story.png)
You may choose the graph you want to view by selecting the combo box on the bottom left which will display a preset graph, except for the scatter plot which will display the scatter plot based on the attributes you selected on the combo boxes on the right.  
The right also contains descriptive statistics of that attribute as well as the correlation between the two attributes.  
# Graph Tab
![Storytelling Tab](https://github.com/Pawat-Sarnchawanakit/year-project/blob/master/screenshots/graph.png)
In the graph tab, you will see a graph.  
You can change the type of the graph displayed by using the combo box at the bottom.  
Using the graph other than the default one is very resource intensive and may crash your system if it is configured poorly.  
# Tree Tab
![Storytelling Tab](https://github.com/Pawat-Sarnchawanakit/year-project/blob/master/screenshots/tree.png)
In the tree tab, you will see the root node named "Game" with the class name of "Datamodel".  
You can right click a node to open a context menu.  
The context menu will have two options:
- Add: this will add a new node as the children of the selected node, it will prompt you to enter the new node's name.  
- Destroy: this will destroy the selected node (and its descendants). Removing the root node isn't allowed and will show a message box saying you aren't allowed to do that.  
The predicted class name of the node will be on the right under the column which says "Predicted ClassName"  
