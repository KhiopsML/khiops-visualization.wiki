* check that the unit tests are OK
* check that the e2e tests are OK
* check with a yarn electron:windows:local the release is launched
(there may be cases where the visual component does not launch once packaged)
* ```yarn setTag x.y.z``` (for tagging and auto pushing)
* manually publish from Github Actions
* create the github release and the release note
* close the github milestone