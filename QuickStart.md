# Quick-Start 
## (or How to play around with Janus and understand the I/O)
=============================================
### QUICK-RUN
- download this [zip](https://www.dropbox.com/s/oxwvxsgf1udbp23/20190322-Janus-dist%5Bplayground%5D.zip?dl=0]). It contains only the essential files to run Janus, i.e., the Jar, a launcher script and 2 example inputs
- reach the folder where you unziped the program in the terminal
- use the command "sh test-Janus-offline.sh"
- find the output in the same folder as "output.json"

### CHANGE INPUT
- if you want to do tests with handwritten traces just modify "test-Janus-offline.txt" file
- if you want to change the input file, modify the variables "TEST_FOLDER" and "TEST_BASE_NAME" in the script "test-Janus-offline.sh" with the path of the new inputfile 
- comment/uncomment the "INPUT_FILE" lines according to your input file,i.e., a text file or a XES file

### READ OUTPUT
- Constraints are defined in the reactive form Activator []-> Target, where both Activator and Target are arbitrary LTLpf formulas. Only a subset of DECLARE constraints is used for now.
- Regardless of the input log, the output events are encoded in characters like "A","B","C",...
- the result is a 3D matrix of bytes to be read as follows:
for each trace -> for each constraint -> for each event of the trace -> byte result = [activator evaluation of (event;constraint;trace)][target evaluation of (event;constraint;trace)]
- Each byte stores the results of both Activator and target evaluation of a given constraint in a specific trace for a specific event.
The left bit is for the activator, the right bit for the target,i.e.,[activator-bit][target-bit]
In details:
     *  0 -> 00 -> Activator: False, Target: False
     *  1 -> 01 -> Activator: False, Target: true
     *  2 -> 10 -> Activator: True,  Target: False
     *  3 -> 11 -> Activator: True,  Target: True

e.g.

```Json
{
	"TRACE-1": [
		{"DECLARE-CONSTRAINT(VARIABLE1, VAR2, ...)": [ {"EVENT-1": 0},{"EVENT2": 1},... ]},

	],
	
	"TRACE-2": [...],	
	
	...
}
```

Notes:
- "test-Janus-offline.xes" in the distributed zip is actually the [SEPSIS](https://data.4tu.nl/repository/uuid:915d2bfb-7e84-49ad-a286-dc35f063a460) event log