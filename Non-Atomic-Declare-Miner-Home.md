Non-atomic-declare-miner is a tool to discover declarative specifications from logs containing information about activity lifecycle (this information are used to identify business rules whose validity strongly depends on the characteristics of the activity lifecycles available in the log). The tool is supported by Declare as declarative process modeling language and is a ProM plug-in. This prototype has been used to validate our technique on both synthetic logs and a real life log recorded by an incident and problem management system called VINST in use at Volvo IT Belgium.  
![Non atomic Declare Miner](https://github.com/processmining/non-atomic-declare-miner/blob/master/images/Versione3_c2.png)

###Getting started

The [distribution](https://github.com/processmining/non-atomic-declare-miner/tree/master/distribution) folder contains a binary distribution of ProM 6.3 with Discriminative Miner Plugin installed.
This release allow the following command line switches:

-Duse-console = "true | false" in order to enable or disable the output in console

-Dlog = "path to logfile"

-Dlifecycle = "xes | bpi" - Choose the reference lifecycle that the input log must conform to (XES standard or BPI2013 one)

-Dconfidence=\<float\> - Choose the confidence threshold that can be used to prune constraints under a given level of confidence
