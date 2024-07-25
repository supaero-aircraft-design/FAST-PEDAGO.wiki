## Add plotting function to the code

It is recommended to put the plotting function you want to implement in FAST-PEDAGO directly into FAST-PEDAGO's code.

Let's take for example a function that plots "stuff". 

Your function should:
 - be added to a new file: fast_pedago/plots/function/stuff.py
 - be named `_stuff_plot`
 - work without using any other ressources than : 
    - **the aircraft output XML file** `aircraft_file_path: str`, 
    - **the aircraft output CSV flight points file** `flight_data_file_path: str`, 
    - **the name of the aircraft** `name: str` (for the legend), 
    - **the [plotly Graph Object figure](https://plotly.com/python/graph-objects/) on which you
want to plot** `fig: go.Figure` 
    (_Your function can use less arguments, but if you have more they won't be used_)
 - plot one aircraft data at a time, and return the plotly figure if you want to be able to plot multiple aircraft on the same figure

Your function can be suited to plot only the data of one aircraft, or the data of multiple aircraft.


## Uniformize plotting function signature

For the code to work, all plotting functions have to have the same arguments and the same type returned.

To do this go to fast_pedago/plots/plot_signatures.py and add:

```python
def stuff_plot(
    aircraft_file_path: str,
    flight_data_file_path: str,
    name: str = None,
    fig: go.Figure = None,
) -> go.FigureWidget:
    return _stuff_plot(aircraft_file_path, flight_data_file_path, name, fig)
```

Here the arguments on the line `return _stuff_plot(aircraft_file_path, flight_data_file_path, name, fig)` are only those that you need. For example if you only need the aircraft XML output file you can write `return _stuff_plot(aircraft_file_path)`.


**! DON'T FORGET TO IMPORT `_stuff_plot` IN fast_pedago/plots/functions/__init__.py**


## Add the plot to the plots that can be displayed

To implement your plot you have to go to fast_pedago/plots/output_graphs_plotter.py and add your graph to the `GRAPH` dictionary.
To do this, choose to which category the plot you made belongs (Mass, Geometry, ...) and add a new key in this category withg the name of your plot. The value associated to this key has to be a list containing **a reference to the new function defined in fast_pedago/plots/plot_signatures.py**, and a boolean: **True if the figure is only made to plot one aircraft, False if the figure can have many aircraft plotted at the same time**:

```python
GRAPH = {
    "General": {
        "Variables": [
            variable_viewer,
            True,
        ],
    },
    "Geometry": {
        "Aircraft": [
            aircraft_geometry_plot,
            False,
        ],
        "Wing": [
            wing_geometry_plot,
            False,
        ],
        "Stuff": [
            stuff_plot,
            False,
        ],
    },
```

**! DON'T FORGET TO IMPORT `stuff_plot` FROM fast_pedago/plots/plot_signatures.py**


You can also modify the `GRAPH` dictionary to remove an existing plot. When your plotting function is in the code and its signature uniformized, you only have to modify this dictionary to see your plot appear in FAST-PEDAGO 