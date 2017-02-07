# Meeting with the stakeholders

## Ismail
### Suggested improvements:
- Request which are open a long time should be better visible (e.g. different color, bold etc)
- Diff is very slow (requests, revisions), sometimes even result in a timeout/error page
- Accepting a request sometimes end with an error page / timeout
- Removing project from watchlist is complicated (going to project page first)
- In general he uses only the his user show so see his open requests
- There again most pain point is too slow diffing 
- Sometimes edits project meta but only to disable rebuilding, publishing or architectures
- Project repository flags are for big projects to complicated -> edit meta is easier (devel:tools:compiler)
- Search is sometimes broken (chrome-gnome-shell)
- Showing if there is already an open request on package show
- Add user in cc on a request to get information on reject, request, comments. Otherwise bookmarking and refreshing necessary
- To many clicks to see the unresolvable of a package from project show page
- Pagination for revision would be nice, there is only show all option which takes lot of time

### General ideas:
- Moving project files to a dedicated tab and use package show as dashboard
- Using user show as a dashboard 

## Ludwig
- openSUSE is build in staging projects
- Groups package submissions in a smart way and submits them to a staging project
- After staging succeeded, the package submission go into factory
- Mostly uses the staging dashboard, currently not part of OBS (/dashboard/openSUSE/Leap:42.3)
- He opened recently quite a bunch of issues on GitHub (https://github.com/openSUSE/open-build-service/issues/created_by/lnussel)
- openSUSE team wrote their own staging engine, currently not maintained and partly broken
- Uses quite often build monitor needs to be fast and smart (9000 packages and one is blocked, only blocked is of interest) 
- Idea to automatically detect build cycles, maybe not possible without human interaction
- openSUSE team wrotes a lot of external scripts and bots, need to setup for every new distribution (ReviewBot, SourceChecker, RepoChecker)
- openSUSE team wrote their own osc plugin (osc-plugin-factory)
- Wonders why maintenance workflow is still used for internal products, staging like openSUSE is easier 
- Idea to load balance for reviews to users

### Most important
- Speeeed of OBS
- Staging plugin

## Rudi
- Maintaining internal OBS (IBS) and helps maintaining instances in Provo and Bangladore (old Novell instances)

### Most important
- Deployment: working packages are crucial
- Code: The whole maintenance workflow is important for internal IBS

## Marcus
- Wrote their own plugin for osc: osc omg
- Using their own "bug tracker" SMASH
- They are very interested in having statistics to meet their KPIs (from bug report till it gets released)
- Editing patchinfo is included in their own plugin
  - faster then via webui
  - plugin already fills fields and makes it easier to edit
- kgraft live patches workflow is something which could be improved (black magic...)
- Statistics about build times would be also necessary to see how long a package build will take (currently it is experience/gut feeling)
- They have scripts to auto release request if all reviews / checks succeeded
- Using the oscqam plugin for reviews
- Created their own maintenance overview page because loading of 300 incidents takes too long
  - Scripts which creates a static maintenance overview page every 15 min
  - Implemented and maintained by Leonardo
