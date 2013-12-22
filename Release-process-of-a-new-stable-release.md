This page will outline the steps required to generate a new release.  Each step will be defined below in detail.  Creating a new stable release has the following steps:
* [[Merge the master branch into the stable branch|Release-process-of-a-new-stable-release#merge]]
* Test until most are reasonably satisfied
* [[Tag the release in the stable branch|Release-process-of-a-new-stable-release#tag]]
* [[Update the change log|Release-process-of-a-new-stable-release#update-change-log]]
* [[Regenerate and push user documentation to SourceForge|Release-process-of-a-new-stable-release#publish-docs]]
* [[Push a new zip file to SourceForge|Release-process-of-a-new-stable-release#publish-code]]
* [[Announce the new release|Release-process-of-a-new-stable-release#announce]]

## <a id="merge"></a>Merge master into stable
A while ago on the mailing list we (kind of) agreed to use the following branch structure in the MisterHouse repository:
 * **master** branch is the branch where we actively develop code on
 * **stable** branch is the branch that contains stable releases for normal users

New development takes place on master until the developers decide it is time for a new stable release. At that point we merge the current master branch into the stable branch, ask developers and users to test the stable branch, and once we have rough consensus we create a new release that we deploy into the stable branch.

Up to now Lieven Hollevoet has created the stable releases but in fact [everybody who had write access](https://github.com/hollie/misterhouse/wiki/Contributing#people-able-to-merge-pull-requests-in-the-main-mh-branch) to the main MisterHouse repository can create a new stable release.

NOTE:  The steps here assume you have write access to the repository _and_ have already setup a clone of hollie/misterhouse.  If you are unsure of how to do this then first [read up the docs](https://github.com/hollie/misterhouse/wiki/Contributing#developing-using-git) and lets then talk about it on the mail list.

To create and publish a new stable release go through the following steps:
```
   git pull 
   git checkout stable
   git merge master
```

This ensures your local clone is up to date with hollie/misterhouse, changes the working copy to stable and then merges all changes that were applied from master into stable.

Update the version numbers in the user documentation `docs/download.pod`.  This may not be necessary in the future once Issue #336 has been resolved.

Then, update the version number in the VERSION file and finally commit the updates:
```
   git stage VERSION docs/download.pod
   git commit -m "Upped version to v3.0"
   git push origin stable
```
**NOTE:** The string in the VERSION file must be in the format v\<major\>.\<minor\>, no more or less, to support automated version checking in the MisterHouse interface

The [stable.zip link](https://github.com/hollie/misterhouse/archive/stable.zip) on the GitHub page will automatically be updated to the latest stable.  Now it is time to ask others to test the new stable version.  This process should be repeated from the top until all intended defects have been corrected.  It might be worth while to use `rc99` in the version string (i.e. `v3.1-rc1`) until ready to tag the release.

## <a id="tag"></a>Tag the release in the stable branch
Once all of the desired defects have been corrected and any user documentation updates are complete, it is time to finalize the release.  This starts by tagging release.
```
   git tag -a v3.0 -m "New stable release version 3.0"
   git push origin v3.0
```
**NOTE:** The tag must be in the format v\<major\>.\<minor\>, no more or less, to support automated version checking in the MisterHouse interface

The [stable.zip link](https://github.com/hollie/misterhouse/archive/stable.zip) on the GitHub page will automatically be updated to the latest stable, and the [releases](https://github.com/hollie/misterhouse/releases) page will automatically list the current and the previous versions for later reference.

## <a id="update-change-log"></a>Update the change log
Update the [changelog page](https://github.com/hollie/misterhouse/wiki/Changelog) for the new release and add a placeholder for adding new info for the upcoming release.

## <a id="publish-docs"></a>Regenerate and push user documentation to SourceForge
First make sure that any required user documentation changes were made as part of the defect corrections for the release in the steps above.  The MisterHouse user documentation is stored in `.pod` and `.html` files in the source tree `docs/` directory. The process to changes to these documentation files is the same as for any other source code change.
* Update local Git repository
```
cd { where your MH git clone lives }
git checkout master
git pull origin (or upstream)
```
* Generate the HTML from .pod where needed
```
cd docs
../bin/update_docs (ignore the complaint about html_alias_docs)
```
* Use SCP to copy the files to html.sourceforge.net
```
scp *.html *.css *.gif lib/*.html \
{yourusername}@web.sourceforge.net:/home/project-web/misterhouse/htdocs
```
The web site is currently [misterhouse.sourceforge.net](http://misterhouse.sourceforge.net). This site can only be updated by individuals that have been given specific permissions to update the files.

## <a id="publish-code"></a>Push a new zip file to SourceForge

## <a id="announce"></a>Announce the new release

