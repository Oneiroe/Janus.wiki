# Declarative Process Model Discovery


### COMMAND DETAILS:
This is the expected command to launch the Janus mining:

    `java -cp Janus.jar ${JANUS_MAINCLASS} -iLF ${INPUT_LOG} -s ${SUPPORT} -c ${CONFIDENCE}`
where:
- JANUS_MAINCLASS can be either "minerful.JanusMinerStarter" or "minerful.JanusOfflineMinerStarter", respectively the classic online-ready algorithm and the offline faster one
- INPUT_LOG the path to the input log file. If the file is a TXT text file add the following option "-iLE strings"
- SUPPORT/CONFIDENCE thresholds of the respective measures. It is expected a real number between 0.0 and 1.0

#### Optional Parameters
`-encodeTasksFlag,--flag-encoding-tasks                Flag if the output tasks/events should be encoded`

