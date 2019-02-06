NeuroGPS' outputs saved in the _treshold_ folder present some compatibility problems with the ground truth that have to be solved:
1. NeuroGPS' outputs are in .swc format. We need **marker** format to procede with testing.
2. NeuroGPS' outputs use a different reference system different from the one used in the GT. The reference systems must be the same to obtain consistent result from testing procedures.

To solve these problems we have to use the 
`globe_marker_script.py`
situated in the scripts folder. This script modified the output obtained from NeuroGPS in a GT-compatible marker file  with the GT's reference system; so, the file obtained thanks to the `globe_marker_script.py` is comparable with the corresponding GT's stack. 
