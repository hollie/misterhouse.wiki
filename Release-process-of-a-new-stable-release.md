A while ago on the mailing list we (kind of) agreed to use the following branch structure in the MisterHouse repository:
 * **master** branch is the branch where we actively develop code on
 * **stable** branch is the branch that contains stable releases for normal users

New development takes place on master until the developers decide it is time for a new stable release. We stop adding new features, ask developers and users to test the stable branch and once everybody agrees we create a new release that we deploy into the stable branch.

Up to now Lieven Hollevoet has created the stable releases but in fact [everybody who had write access](https://github.com/hollie/misterhouse/wiki/Contributing#people-able-to-merge-pull-requests-in-the-main-mh-branch) to the main MisterHouse repository can create a new stable release.

NOTE:  The steps here assume you have write access to the repository _and_ have already setup a clone of hollie/misterhouse.  If you are unsure of how to do this then first [read up the docs](https://github.com/hollie/misterhouse/wiki/Contributing#developing-using-git) and lets then talk about it on the mail list.

To create and publish a new stable release go through the following steps:
```
   git pull 
   git checkout stable
   git merge master
```

This ensures your local clone is up to date with hollie/misterhouse, changes the working copy to stable and then merges all changes that were applied from master into stable.

Then, update the version number in the VERSION file (should contain major_version.minor_version).
```
   git stage VERSION
   git commit -m "Upped version to v3.0"
   git push origin stable
```

Now stable is ready for tagging.
```
   git tag -a v3.0 -m "New stable release version 3.0"
   git push origin v3.0
```
**NOTE:** The tag must be in the format v\<major\>.\<minor\>, no more or less, to support automated version checking in the MisterHouse interface

That is all, the [stable.zip link](https://github.com/hollie/misterhouse/archive/stable.zip) on the github page will automatically be updated to the latest stable, and the [releases](https://github.com/hollie/misterhouse/releases) page will automatically list the current and the previous versions for later reference.

Finally, don't forget to update the [changelog page](https://github.com/hollie/misterhouse/wiki/Changelog) for the new release and add a placeholder for adding new info for the upcoming release.