Welcome to the Yellowstone-Application wiki!

Currently hosted at https://yellowstoneparkloads.shinyapps.io/yellowstone-application/

**2/14/2019**
- The merge of SatBug&Tantlus_Update branch is on hold due to an issue with a [bug fix](https://github.com/EthanStevensUSGS/Yellowstone-Application/issues/28) causing another issue. Issue #28 re-opened.

**2/12/2019**
- Tantalus Site fixed see [issue #28](https://github.com/EthanStevensUSGS/Yellowstone-Application/issues/28)(resolved) 
- NWIS site had update, see [issue #27](https://github.com/EthanStevensUSGS/Yellowstone-Application/issues/27)(resolved)
- These fixes in SatBug&Tantlus_Update branch to be merged with master after approval of code checks.

**12/19/2018**
- Tantalus site down, needs to be fixed before V2.0-Beta Release
- Falls R. water year added.
- SC/Dis plots newly colored, new symbols
- Updates to nearly all the offline data files (addition of data)

**10/17/2018**
- More offline data to be added in future.
- UI bug fix regarding not publishing GitHubLogo upon deploy
- Tantalus Creek Update fully completed and merged with master branch (Offline/Satellite/Online)

**7/30/2018**
- Tantalus Creek site telemetry system was installed, semi implemented into program, will need some work.

**7/6/2018**
- Overlapping data function for Tantalus not implemented yet, waiting for install. 
- Need to update security for ISI database access, currently allowing user to see test account with no privileges 
- Will not push to master or branch until telemetry system has been installed ~7/22.
- Tantalus Creek Satellite connection established, and implemented data access in program, not on GitHub yet.

**7/5/2018**
- Starting change of data for Tantalus Creek to isi-data center.
- Tantalus creek telemetry system being installed 7/22-7/25/2018

**6/29/2018**
- Attempting to fix [graphics bug](https://github.com/EthanStevensUSGS/Yellowstone-Application/issues/5) with longer load time for overlay on scatter plot.

**6/26/2018**
- [v1.2.1-beta](https://github.com/EthanStevensUSGS/Yellowstone-Application/releases/tag/v1.2.1-beta) released. 
- Error handling improved for NWIS site problems. 
- Ui Bug fix, Sciencbase logo incorrectly called.

**6/25/2018**
- More robust error handling in event NWIS is down. 
- Yellowstone Corwin Springs site SC down since early 6/22/2018

**6/22/2018**
- Bug found in v1.1.0-beta, v1.2.0-beta pushed
- v1.1.0-beta pushed

**6/21/2018**
- v1.1.0-beta TBP tomorrow 
- UI enhancements 

**6/20/2018**
- [Bug fix](https://github.com/EthanStevensUSGS/Yellowstone-Application/issues/19), in Updates v1.0.1-beta (NP)
- Waiting on USGS approval + meta-data publication
- Updated Manual to include section 9, Addition of Constituents 
- Imported repository to GitLab

**6/19/2018**
- Researching machine-learning in R to possibly implement predictions into the program.
- Waiting on meta-data publication and director approval before v1.0.0
- Pre-release v1.0.0-beta 

**6/18/2018**
- Requesting push to USGS repository
- Final revisions to manual

**6/12/2018**
- Software manual revising 
- Citations and package section in manual (pulled)

**6/11/2018**
- Software manual editing.

**6/8/2018**
- For the future, we would like a more robust input file system (automatic updating, less formatting)
- Software Manual Polishing
- Ethan 6/5 Updates Pulled, see [Updates 6/8](https://github.com/EthanStevensUSGS/Yellowstone-Application/pull/15) for details
- Yellowstone Deploy Crashing Bug fixed, see [Issue 14](https://github.com/EthanStevensUSGS/Yellowstone-Application/issues/14)

Deployed code today to shiny app servers, some performance issues and bugs, will be addressed tmro.

**6/7/2018**
###### Done
- Updated GitHub Read.md photos for new manual
- Old Faithful offline data, and water years implemented (not in branch yet)
- Updated software manual with improvements to the "addition of sites" tutorial

###### To-Do
- Maybe release of V1.0.0
- Update Software Manual with any additions
- Pull branches
- User error handling improvements 
- Old faithful data being added today

**6/6/2018**
  * Clarifying improvements to overlap function 
  * Information on new water year functions added, function and input file changes
- Software Manual (TBP)
  * Firehole Data Updated, more offline data.
  * Constituent water year compatible input files, raw data separated into water years instead of previously calculated.
  * Tantalus data (Offline, Avg, Year) 
  * License as deemed necessary by USGS in own branch 
- File Updates (TBP)
  * Only compatibility with new Tantalus site. 
- Ui.R updates (TBP)
  * Notification to user upon requesting dates out of range, start of robust error handling.
  * Tantalus Creek implemented
  * All constituent water years implemented (bar graph & new input files)
  * More robust overlap function, relies on offline data function for user input errors
- Server.R updates (to be pulled in near future)
- Updates being put in Ethan 6/5 update branch
- Work continues with data updates, Madison, Firehole, and Tantalus 

**6/5/2018**
- License Added, USGS code.
- Ethan- Tantalus Updates became too outdated for pull request, being used for understanding of program, will be delted in several days. Ethan-6/5 Updates will be pushed later in day.
- All River sites excluding Firehole Old Faithful (No Data) and Falls R. (Not enough Data), have been updated to include new water year constituent compatible input files. (not yet pushed)
- Work continues on getting the rest of the river sites updated Water Year Files to be compatible with new water year constituent code.

**6/4/2018**
- Madison, Yellowstone, Fire-hole (WY), and Gibbon R. all have updated Water Year Input Files, work successfully with all constituents. Nothing has been uploaded to the update branch, still a lot to push to master. 
-Update: Total bench marked time added with new feature, 1.75s, proceeding with overhaul but this has yet to be tested.
-We are changing the SiteWater-Years input file to raw data separated into years, and calculating total loads based on the constituent selected. The concern of this is the effect it may have on benchmarks and run time
- In order to do this we need to streamline the water years feature so that during future updates (new correlations), we do not need to re-calculate the water years. 
- Work began on on creating water years for all constituents.
- Bar Graph used to solve bug and data clarity issues for water year (Not Pushed)

**6/1/2018**
- To-Do, find if we want water year data for more than just chloride.
- Tantalus Creek implemented in server (not pushed to master)
- Water year info put into bar graph in server.R (not pushed to master)
- Hyperlinks bug fixed
- Software Manual On Github in Readme.md
- Server & Ui updates pushed, Falls implemented, Snake data range changed.
- Falls R. Site Data added (note no water year or average data, not enough history)
- Snake Data Updated

**5/31/2018**
- Cloned project to USGS OpenSource on GitLab (need to submit proposal for public access)
- Tantalus Creek in the works
- Started to upload and format the software manual.
**5/31/2018**

