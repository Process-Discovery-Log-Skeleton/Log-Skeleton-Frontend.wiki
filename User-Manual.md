<h2 align="center">User Manual 👩🏽‍🏫</h2>

## Table of contents:
- [General](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#general)
- [Importing event logs](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#importing-event-logs)
  - [Importing CSV files](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#importing-csv-files)
- [Navigation](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#navigation)
  - [Navigationbar menu](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#navigationbar-menu)
  - [Status bar](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#status-bar)
  - [Zoom & Pan](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#zoom--pan)
- [Visualisation of the Log Skeleton](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#visualisation-of-the-log-skeleton)
  - [Nodes](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#visualisation-of-the-log-skeleton)
  - [Edges](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#edges)
  - [Node coloring](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#node-coloring)
  - [Edge filtering](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#edge-filtering)
  - [Activity tooltip](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#activity-tooltip)
- [Forbidden & Required activities](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#forbidden--required-activities)
- [Filtering activities](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#filtering-activities)
- [Filtering relationships](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#filtering-activities)
- [Noise Threshold](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#noise-threshold)
- [Troubleshooting](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#noise-threshold)
  - [Error messages](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#error-messages)

## General

This web-based application provides a way to visualize a Log Skeleton model in an interactive way. For further information on the **Log Skeleton** and **Event logs** please click [here](https://arxiv.org/abs/1806.08247).
The running application can be found following this link: 

https://log-skeleton-frontend-lzrv6ft6ka-ey.a.run.app.

**Warning when using the provided link!**
The server running the application runs on very limited resources. This may cause unexpected behaviour especially when using large event logs.
Please **DO NOT** upload large event logs to the hosted version of this application. Instead run a local version of the application on you computer. All files that are relatively small are fine to use on the hosted version. An example for that is the `running-example.xes`.

## Importing event logs

The application supports two types of event log files, other file types will not be accepted.

1. [XES](http://www.xes-standard.org/_media/xes/xesstandarddefinition-2.0.pdf)
2. [CSV](http://www.processmining.org/logs/csv)

Please head over to the linked pages to read about standard definitions.

In order to load an event log file there are two separate ways.

###### 1. Use the green `Load event log file` button

One way to load an event log is by using the `Load event log file` button in the center of the staring page.

<img src="imgs/load-event-log-button.png" width="300px"/>

After clicking on the button a _file picker_ will appear.
Choose your `.xes` or `.csv` file and submit the file.
Continue reading at [Importing CSV files](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#importing-csv-files), in case your event log is `CSV` based.
Otherwise continue reading at [Transition to the main view](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#transistion-to-the-main-view).

In case of any Errors or unexpected behaviour, please head over to the [troubleshooting](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#troubleshooting) for more information.

###### 2. Use the `New event log` button
Another way to load an event log is by using the `New event log` button.
Open the navigation menu on the top right:
<img src="imgs/nav-menu.png" width="600px"/>

After that click on `+ New eventlog`:

<img src="imgs/new-event-log.png" width="300px"/>

As in the first section, a _file picker_ will appear to choose a `.xes` or `.csv` file. Choose your event log file and submit it.
Continue reading at [Importing CSV files](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#importing-csv-files), in case your event log is `CSV` based.
Continue reading at [Transition to the main view](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#transistion-to-the-main-view).

###### Use `Example event log`
A third way to get started is by clicking on the `Use example event log` button right below the green `Load event log file` button mentioned in the first section.

<img src="imgs/use-example.png" width="300px"/>

###### Transition to the main view
After you have chosen your event log file and was successfully uploaded (indicated by the `Registered event log` notification) the application will transition into the main view.

You should find yourself in a similar view like this:

<img src="imgs/main-view.png"/>

For any unexpected behaviour, please head over to the [troubleshooting](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#troubleshooting) section.


#### Importing CSV files

When you want to import CSV files there are a few things that need to be set up.
Two things are required to import CSV files.
- An identifier column for the traces
- A prefix that identify trace attributes

The application requires a column to identify activities in a trace and a column to identify traces.
The identifier of the activities has to be a postfix of the identifier for the traces.
In the frontend the `trace identifier` and the `prefix` have to be specified. 
By that the application can determine which identifier belongs to the activities.
The prefix value default to `case:` since this is commonly used.

The User Interface provides a list of the possible columns of the select `.csv` file.
Select the column that identifies traces.

If your `.csv` file has a different case prefix please specify it in the input field below.

<img src="img/../imgs/csv-picker.png" width="300px">

**Example:**

In this example `CSV` file `concept:name` is the identifier for the activities and 
`trace:concept:name` is the identifier for the traces. You can see that the first two rows
both have `Trace1` in the `trace:concept:name`. That means they are in the trace.

| concept:name  | trace:concept:name | name    |
| ------------- |:-------------:    | -----:  |
| request       | Trace1            | Request |
| order         | Trace1            |   Order |
| abort         | Trace2            |    Abort |
| ...           | ...               |,,,      |

To import this file you have to select `trace:concept:name` in the trace identifer selection shown in the picture above. Since `trace:` is the prefix for the trace identifiers, `trace:` has to be passed in the input field.

`trace:` + `concept:name` = `trace:concept:name`

Continue reading at [Transition to the main view](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#transistion-to-the-main-view).

## Navigation

#### Navigationbar menu

<img src="imgs/nav-menu-unannotated.png" width="400px"/>

###### 1. `New event log`

For further info on this button please click [here](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#2-use-the-new-event-log-button)

###### 2. `Clear`

The `Clear` button provides a way to return back to the starting page of the application.
By clicking on the button the application will get reset and the log skeleton model will get removed.

###### 3. `Reset`

The `Reset` button provides a way to reset the application.
In contrast to the `Clear` button this time the log-skeleton model will not be removed. The only thing that happens is that all the settings are reset to its default value.


#### Status bar

The statur bar in the navgiation bar provides an indication for the user
whether the file uploaded is correct.
In case of a green checkmark as seen in the image below the 
file was successfully imported by the application.

<img src="imgs/status-succ.png" width="300px">

Nevertheless, in some cases the application is not able to import the file.
Errors are indicated by the red cross. By clicking on the
status bar section in the navigation bar the `Status` overlay can be opened.

<img src="imgs/status-err.png" width="300px">

Keep in mind that there are many scenarios where the importing can fail.
Some of them are:
- Broken event log file
- Offline backend servers
- Wrong file type

For any unexpected error messages, please head over to the [troubleshooting](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#troubleshooting) section.

#### Zoom & Pan

The Log-Skeleton graph view provides a way to zoom in and out and pan the graph.

Zooming can be done with the mouse wheel while hovering over the main view.
The zooming is limited to a minimum of `50%` and up to `600%`.
The current zoom level can be seen in the top left corner of the main view while you are zooming (It will disappear after the zooming). 

By dragging the main view with your mouse you can move either the entire graph around or by dragging on the text of a node you can move a single node around.

## Visualisation of the Log Skeleton

The log skeleton model is visualized in a graph model.

#### Nodes
The nodes of the graph represent the activities in the event log. Additionally the activities of the extended traces are added. The `Trace-Start` activity is indicated by the `🚀` icon and the `Trace-End` by the `🏁` icon.

The name of the activity is trimmed to fit into the size of the circle. You can determine the actual name of the activity by either hovering over the text and wait for the full name to appear or by clicking on the name.


#### Edges

The relationships of the log skeleton model are indicated by edges in the graph representation between two activities.
The markers on the start the end of the edge define the type/s of relationship between activities.

###### `always after`
The `always after` relationship is indicated by an outlined rectangle on the one side and an filled arrow head on the other side of the edge.

<img src="imgs/always_after.png" width="200px"/>

In the example above `check ticket` is `always after` `register request`.

###### `always before`
The `always before` relationship is indicated by an outlined rectangle and a filled arrowhead both on the same side of the edge.

<img src="imgs/always_before.png" width="200px"/>

In the example above `register request` is `always before` `check ticket`.

###### `never together`
The `never together` relationship is indicated by filled rectangles on both sides of the edge.

<img src="imgs/never_together.png" width="200px">

In the example above `pay compensation` is `never together` with `reject request`.

###### `next one way`
The `next one way` relationship is indicated by an outlined circle on the one side of the edge and a filled arrowhead on the other.

The `next one way` corresponds to the `directly follows` relationship in the linked paper. Further the `directly follows counter` is not visulalized in the application.

<img src="imgs/next_one_way.png" width="200px"/>

In the example above `reinitiate request` is `directly followed` by `examine thoroughly`.

###### `next both ways`

The `next both ways` relationship is indicated by an outlined circle and a filled arrowhead on both sides of the edge.
The `next both ways` relationship corresponds to the `next one way` relationship in both directions.

<img src="imgs/next_both_ways.png" width="200px"/>

In the example above `check ticket` and `examine thoroughly`   `directly follow` each other in both directions. That means they are `next both ways`.

#### Node coloring

The color of the nodes indicate the `equivalence` relationship. Nodes with the same color are in the same equivalence class.

<img src="imgs/equivalence.png" width="200px">

In the example above `decide` and `check ticket` are in the same equivalence class but `pay compensation` is not.

#### Edge filtering

In order not to clutter up the entire graph with information the graph is often represented in a reduced way.

###### 1. Transitive reduction of the `always` relationship

Since both `always` relationships are transitive it does not make sense to show every pair in the relationship.
Instead the _transitive reduction_ of the relationship is shown. That means in the actual relationship every node has an edge to all nodes it can reach starting form itself.

###### 2. Relationship hierarchy

Sometimes it can happen that two activities appear together in multiple relationships. For example it can happen that a pair is both in `always after` and in `next one way`.
In that case the only the `always after` edge will be shown since this provides more information than `next one way`.

Same principle applies for `always before` relationship.

###### 3. Relationship merge

Nevertheless, in some cases it is possible to merge the edges of the relationship. 

For example the `always after` and `always before` relationship can be displayed together.

<img src="imgs/always_after_before.png" width="200px">

The example above shows how the edges can be merged together.

<img src="imgs/next_before.png" width="200px">

The example above show how the `next one way` and `always before` can be merged together.

The same principle can apply to other types of relationship pairs.

#### Activity tooltip

By clicking on a node the application is going to present a 
tooltip in order to display the full name on the node alongside the `counter` relationship of the log skeleton.

<img src="imgs/counter.png" width="300px">

The example above shows the tooltip for the `register request` activity.


## Forbidden & Required activities

On the left side of the application the `required` and `forbidden` activities can be set.

<img src="imgs/forbid-req.png">

By clicking onto certain activities they will either be _required_ or _forbidden_. Red marked activities indicates `forbidden` and green marked indicate `required`.

Forbidden activities means that only traces will be included into the analysis that **do not** include all the forbidden activities.

Required activities means that only traces will be included into the analysis that include **all** of the required activities.

## Filtering activities

On the right hand upper side of the application the graph can be filtered to only display certain activities.

<img src="imgs/filter-ac.png">

Blue marked activities indicate that these activities are shown while gray marked activities indicate that they are not shown. 

Remember that the `always` relationships are transitive. That means that not showing a certain activity may causes other edges no show up.

## Filtering relationships

On the right-hand side of the application the graph can be filtered to only display certain relationships

<img src="imgs/filter-rel.png">

As in the activity filtering: Blue marked relationships indicate the relationships that are shown currently while the gray relationships indicate the ones that are not shown.


## Noise Threshold

On the right hand lower side of the application the `noise threshold` can be adjusted.

<img src="imgs/nosie.png">

The `noise threshold` only applies to `always after`, `always before`, `never together` and `equivalence`.

Setting the `noise threshold` parameter to a certain percentage `x` means that the condition for two activities to be in a certain relationship has to be true in `1 - x` traces.

**Warning when using th `noise threshold`!**

Setting the `noise threshold` to a certain percentage can cause unexpected edges between certain cases. For example it can cause that the `TRACE START` is `always after` some other activity. This is not a bug. This is caused by the definition of the relationships.
So be careful with using the `noise threshold` and check the definitions of the relationships.


## Troubleshooting 

### Error messages

The application provides a notification system to inform the user 
of any critical changes in the application.

As seen in the image below in the top right corner an error notification message is provided. In this case the uploaded file is of a unsupported file type.

<img src="imgs/error-msg.png">

A few of the commonly fired error messages are explained below.
For any unexpected behaviour please contact the development team for further support.

###### `Failed to fetch`
This error indicates that something is broken in the backend.
Probably the backend servers are currently down. Just try to come back later.

###### `File type not supported`
This error message indicates the you have chosen a wrong file type.
The application only supports `.xes` or `.csv` files.
Head over to the [importing section](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Frontend/wiki/User-Manual#loading-an-event-log-file) of the User Manual for more information on how to import files.

###### `Could not import file`
This error message indicates that the file you have chosen is broken.
Probably the event log you have imported has a syntactical error.
Further check if all of you traces and activities follow the `concept:name` standard (only applies to `.xes` files) when using `XES` files.
In case of `CSV` check whether your `case prefix` and `trace identifier` are correct.

