# Summary

1. I thought the main app was fully-featured, but it looks like the report integration did not work. The report still works with the dev up (hosted in the 'netterie/HIVBackCalc_App' repository), in a fresh R session. 

2. See the Wiki to-do page

# 2016

## August 5
1. Syncing old and new apps one last time. After this, switching to using branches of the main app to do dev work and merge in edits sequentially, rather than having loads of changes to merge in at once (bad for debugging, rolling back, etc) 
* Features added to main: app report and time step tab (note: I worked on the exact solution to the bias calculation, and it's much easier as a relative increase than an absolute increase, but the latter is of more relevance. So I'm sticking with simple empirical results. See Project Support/Time Step). 

2. I wanted to commit the dev app to github before porting changes over to the main. Saw uncommited changes, and I don't know what they are. Great!! :(

## April 14
1. Commented out verbatimTextOutputs for plot clicks for TID and results plots. Something has changed to make (I'm guessing here) faceted ggplots not work with plot clicks

## April 12 
1. Archived the old, main app in HIVBackCalc_App/archive/2016-04 and committed the archive to the repo
* Have to be careful - can't copy "app" folder over, because it's under version control as a separate repo, which messes things up. Have to make a new folder and copy files into there

2. Changed subgroup and strata so that the defaults are 'All' and 'mode2' strata, but you can choose no strata for 'All'. stratVar() is hardcoded so that no strata are allowed for subgroups, e.g. race=His


