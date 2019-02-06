We are now ready to test NeuroGPS using our dataset.
The test file is `F1_ORACLE_LOSO.py`, where are implemented the Oracle and Leave-One-Stack-Out functions, described in [Tests Overview ](https://github.com/pisalore/neuroGPS_testing/wiki/Tests.wiki) section. To start the computation it's sufficient to run the `F1_ORACLE_LOSO.py`, all it's already setted.
The computation is divided into two parts:
* **Oracle function**. For each stack, it's calculated the couple of treshold-minimum radius that realize the best F1-score. All the results are desplayed. At the best treshold, minimum radius and F1-score are hghlightd for each stack.

> Treshold and min. radius:  T7_R5
DEBUG reading treshold\treshold_7\T7_R5\x007038_T7_R5.marker...
Solving max weight matching (840 nodes, 544 edges)
|pred|=189 |true|=651  P: 93.65 / R: 27.19 / F1: 42.14 ==== TP: 177 / FP: 12 / FN: 474

_A typical output that describes the F1-score calculation for the output of NeuroGPS for the stack x007038 with treshold = 7 and minimum radius = 5_  
* **pred** indicates the neurons individuated by NeuroGPS;
* **true** indicates the neurons actually in the stack analized;
* **P** indicates the precision;
* **R** indicates the recall;
* **TP** indicates the true positivs;
* **FP** indicates the false positives;
* **FN** indicates the false negatives;

> |SUBSTACK|: x004647.marker |TRESHOLD AND MIN RADIUS USED|: T4_R3 |BEST F1|: 78.86

_A typical final output ot the Oracle function, that indicates the treshold and minimum radius values that realizes the best F1-score for the x004647 stack_.

* **Leave-One-Stack-Out function**. LOSO function is implemented in the second part of the code and uses the results obtained by the Oracle function. LOSO indicate to use for the _nth stack_ the treshold and minimum radius values which allowed to realize the higher F1-score among all the other _n-1_ stack of images. 

>LOSO FOR THE STACK: x013442.marker . CALCULATING F1 WITH TRESHOLD AND MIN RADIUS T5_R5
Solving max weight matching (257 nodes, 141 edges)
|pred|=116 |true|=141  P: 92.24 / R: 75.89 / F1: 83.27 ==== TP: 107 / FP: 9 / FN: 34


_Legend for read the output_:
* **pred** indicates the neurons individuated by NeuroGPS;
* **true** indicates the neurons actually in the stack analized;
* **P** indicates the precision;
* **R** indicates the recall;
* **TP** indicates the true positivs;
* **FP** indicates the false positives;
* **FN** indicates the false negatives;
