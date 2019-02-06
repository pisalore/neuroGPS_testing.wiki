We are now ready to test NeuroGPS using our dataset.
The test file is `F1_ORACLE_LOSO.py`, where are implemented the Oracle and Leave-One-Stack-Out functions, described in [Tests Overview ](https://github.com/pisalore/neuroGPS_testing/wiki/Tests.wiki) section. 
The computation is divided into two parts:
* **Oracle function**. For each stack, it's calculated the couple of treshold-minimum radius that realize the best F1-score. All the results are desplayed. At the best treshold, minimum radius and F1-score are hghlightd for each stack.

>-----------------------------------------------------------------------------------------------
|SUBSTACK|: x004647.marker |TRESHOLD AND MIN RADIUS USED|: T4_R3 |BEST F1|: 78.86
-----------------------------------------------------------------------------------------------
