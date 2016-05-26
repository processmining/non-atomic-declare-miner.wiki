Non-atomic-declare-miner is a tool to discover declarative specifications from logs containing information about activity lifecycle (this information are used to identify business rules whose validity strongly depends on the characteristics of the activity lifecycles available in the log). The tool is supported by Declare as declarative process modeling language and is a ProM plug-in. This prototype has been used to validate our technique on [both synthetic logs and a real life log] (https://github.com/processmining/non-atomic-declare-miner/wiki/Experiments) recorded by an incident and problem management system called VINST in use at Volvo IT Belgium.  
![Non atomic Declare Miner](https://github.com/processmining/non-atomic-declare-miner/blob/master/images/Versione3_c2.png)

###Getting start

The [distribution](https://github.com/processmining/non-atomic-declare-miner/tree/master/distribution) folder contains a binary distribution of ProM 6.3 with Discriminative Miner Plugin installed.
This release allows the following command line switches:

-Duse-console = "true | false" - switches output between console and file on disk

-Dlog = "path to logfile" - redirects output to the specified file (the default is log-<timestamp>.txt)

-Dlifecycle = "xes | bpi" - switches the reference lifecycle that the input log must conform to (XES standard or BPI2013)

-Dconfidence=\<float\> - chooses the confidence threshold that can be used to prune constraints (all rules below the provided confidence will be filtered out

