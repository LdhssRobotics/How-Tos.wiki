## Get current code

To bring the downstream (local) repository up-to-date with code & metadata changes from the upstream (github) repository, we will _pull_ and _rebase_ locally<sup>1</sup>.

As the name implies, _pull_ will look at the upstream repository for any committed changes since our last shared "common ancestor", and pull those changes into our local repo.

1. Right-click on the project in the Project Explorer, and select:

        Team > Pull

  Eclipse / Git will contact the upstream server and get a list of available "fast-forward" tags. These will include both commits and explicitly added tags.

2. Select the point in the upstream repository that we want to align with, then go.

  Depending on the number of changes, and speed of your connection, this could take from several seconds to minutes to complete.

  When done, your local repository will include all the changes from the upstream repository, and all the content of your local repo. However, the local copy may not be a match for the upstream; for example, a file that had been moved from one directory to another upstream, will appear in both places locally. To complete our operation, and resolve these sorts of issues, we will _rebase_ our local repo.

3. Again, right-click on the project in the Project Explorer, and this time select:

        Team > Rebase

 When this operation completes, our local will have rebased to an exact match for the upstream _head_ revision, with any local changes re-applied over top.

## Commit local changes

Under construction.

## Push local changes upstream

Under construction.
___
<sup>1</sup>There are other ways to accomplish this step. For instance, we could _pull_ and _merge_, which would join the changes received from the upstream repository with the changes we've made locally. However, a _rebase_ operation will typically be much cleaner