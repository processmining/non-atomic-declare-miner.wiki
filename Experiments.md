The proposed approach has been applied on:
* synthetic logs
* BPI challenge 2013


###Synthetic logs

The synthetic logs are obtained from the insurance claim process presented in [Bose, 2012].
This process describes the handling of health insurance claims in a travel agency, from the
registration up to the claim archiving. The logs have been generated artificially by injecting them with 3 different behaviors.
The experiments with synthetic logs have been conducted to verify that (i) the lifecycle identification with event correlations has been correctly implemented and (ii) the mining results reflect the behavior injected in the 3 synthetic logs: [log case a] (https://github.com/processmining/non-atomic-declare-miner/tree/master/experiments/synthetic-log-a/synthetic-log-a.xes)), [log case b](https://github.com/processmining/non-atomic-declare-miner/blob/master/experiments/synthetic-log-b/synthetic-log-b.xes) e [log case c](https://github.com/processmining/non-atomic-declare-miner/tree/master/experiments/synthetic-log-c/synthetic-log-c.xes)). The corresponding processes are respectively reported in [Figure 1] (https://github.com/processmining/non-atomic-declare-miner/blob/master/images/loga.png), [Figure 2] (https://github.com/processmining/non-atomic-declare-miner/blob/master/images/logb.png), [Figure 3](https://github.com/processmining/non-atomic-declare-miner/blob/master/images/logc.png).

###BPI Challenge 2013

The log has been taken from an incident and problem management system called [VINST] (http://www.win.tue.nl/bpi/doku.php?id=2013:challenge&redirect=1id=2013/challenge). The VINST system includes the
activities required to diagnose the root causes of incidents and to secure the resolution of those problems ensuring high levels of service quality and availability of services operated by Volvo IT.
The log contains 7,554 cases and 65,533 events and is characterized by four different activities and 14 event types like.
For this log, the lifecycle identification has been performed through a FIFO-based approach.