**ULTIMATELY, PORT OVER TO ISSUES**

# Urgent
	Check sync between dev and main apps - I couldn't use the main app to generate a report, dammit!
	Sync manual and website with local main app
	Report does not run in main app - because word_styles is missing? 
	
	Warning in normalizePath("report.Rmd") :
	  path[1]="report.Rmd": No such file or directory
	Warning in normalizePath("word_styles.docx") :
	  path[1]="word_styles.docx": No such file or directory
	Warning in normalizePath(path, winslash = winslash, mustWork = mustWork) :
	  path[1]="report.Rmd": No such file or directory
	
	Get this error running the demo app for a 2nd time in the same R session:
	Error : all(sapply(list(wrap, sep, copula), function(x) is.character(x) &&  .... is not TRUE
	
	Where does format_eHARS() go wrong? 
	I'm thinking I need a workflow diagram that includes the package and the app, because I had forgotten that I sometimes make local changes that aren't posted to the web version! Must include git commits in the workflow, since I tend to forget. 
	roxygenate to have the manual include aggregateDiagnoses and remove Here1 Here2 Here3 Here4 Here5
	Remove error you sometimes get when you don't click through Load Data tabs and go straight to estimation - I'm not sure I can even reproduce this

# Formatting/Diagnostics
	Ability to download formatted data
	Add validate statements http://shiny.rstudio.com/articles/validation.html
	1h - Unlink the ehars formatting from its upload
		This will take a little while because the formatted ehars data are a list, so I made "rawdataList" different from "rawdata"…in any case, it's a strange choice and I think it will take at least an hour to change and fix all the downstreams actions it breaks
		Then, to the load/display data tab, add the variable summary tables which should apply to UN-formatted ehars data. That will allow diagnosis of problems before anything else breaks the app.
	Before-you-begin warnings about the data: year start, year stop

# Examine Data
	Move "all" row in standard everHadNegTest table to be bottom row
	Change plot-clicks in the two plots to not have decimals at all


# Results
	START HERE: 2h - TID: remove PDF plot (will have to change package to provide an un-paneled version of S(x)) - also, change the tick marks to be every 1 year not every 5
		Should the table and plot communicate the right bound of the interval, not the left? Think about what's actually happening here.
		Table must indicate the Upper Bound, too
	If there's a stratum for 'All', display the separate TIDs, not the combined one
	Restore plot clicks? Investigate if possible with faceted ggplot plots
	Add a simple incidence graph
	Make it easier to get subgroup, or at least strata, results. Use the KC update in Sept 2016 as an example - what would have made that fast?
	
# Help Page
	Link back to website, not just the manual
	Describe each


# Misc
Busy.js - have it work even if it's not the first run of the back-calc (i.e.  You go and change the subgroup, re-run, and busy.js still works)

Diagnostics:
	• TID among yes's separately from yes's and no's
	• TID table, not just plot



PDF/HTML report with all the outputs that the app shows?
PDF/HTML report of data formatting


Speed: what slowed it down after I implemented the package?

Frontpage:
	• Warning about things that have changed from the paper
	• Instructions about the data? --or add that to the manual? 
		○ Years to select (start of solid reporting, end before reporting delay)

Tables of results, not just plots
	• Plot interaction: http://shiny.rstudio.com/articles/plot-interaction.html
