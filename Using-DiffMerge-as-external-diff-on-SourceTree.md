> **Last content update:** 2020-12-19 (before this header was added; see [page history](https://github.com/rajivkanaujia/alphaworks/wiki/Using-DiffMerge-as-external-diff-on-SourceTree/_history)).
>
> **Mac platform:** Unless otherwise noted, the Mac instructions were originally performed on Intel-based Macs.

# Background #
Besides using command line to check Git (source control) changes, I like to use a visual too from time to time. Visual Studio Code has good support for such functionality.

<!-- ![](https://github.com/rajivkanaujia/alphaworks/blob/master/images/diffmerge_001.png) -->

<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/diffmerge_001.png" width=100% height=100%>

<br>

I also use Sourcetree that gives me a better visuals for the repos I have cloned etc. However, when I try to use External Diff, the Sourcetree  fails to load DiffMerge which I use for doing visual diffs. This article will help in configuring DiffMerge and Sourcetree to work together and enable DiffMerge as external diff tool.


# Install DiffMerge #
Download and install DiffMerge from https://sourcegear.com/diffmerge/
For Mac, the version I used at the time of writing this document was DiffMerge.4.2.1.1013.intel.stable.dmg
Once you launch it you will find "Extras" folder. Copy the diffmerge.sh to a folder which is in your path. All my scripts are located at ~/Development/git/alphaworkspvt/scripts/ and they don't contain any secrets/keys in them (security is important).


<!-- ![](https://github.com/rajivkanaujia/alphaworks/blob/master/images/diffmerge_002.png) -->

<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/diffmerge_002.png" width=50% height=50%>

<br>

Its a simple script to locate and execute DiffMerge command. Make changes as needed.
```
DIFFMERGE_PATH=/Applications/DiffMerge.app
DIFFMERGE_EXE=${DIFFMERGE_PATH}/Contents/MacOS/DiffMerge
exec ${DIFFMERGE_EXE} --nosplash "$@"
```

# Install and configure Sourcetree #
1. Download and install Sourcetree from https://www.sourcetreeapp.com

2. Configure Sourcetree so that you can see all your repositories (local or remote) that you work on.
    -  Local

        <!-- ![](https://github.com/rajivkanaujia/alphaworks/blob/master/images/diffmerge_003.png) -->

        <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/diffmerge_003.png" width=70% height=70%>

    -  Remote

        <!-- ![](https://github.com/rajivkanaujia/alphaworks/blob/master/images/diffmerge_004.png) -->

        <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/diffmerge_004.png" width=70% height=70%>

<br>

3. Configure Diff in the Sourcetree properties. Although you will fine "DiffMerge" as one of the Visual Diff Tool or Merge Toll, it does not work unless you configure it as a Custom

    <!-- ![](https://github.com/rajivkanaujia/alphaworks/blob/master/images/diffmerge_005.png) -->

    <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/diffmerge_005.png" width=70% height=70%>

    - Diff Command: `/Users/rajiv/Development/git/alphaworkspvt/scripts/diffmerge.sh` and Arguments: `$LOCAL $REMOTE`

    - Merge Command: `/Users/rajiv/Development/git/alphaworkspvt/scripts/diffmerge.sh` and Arguments: `$LOCAL $REMOTE $BASE $MERGED`

4. Run an external Diff

    See the diff on the Sourcetree

    <!-- ![](https://github.com/rajivkanaujia/alphaworks/blob/master/images/diffmerge_006.png) -->

    <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/diffmerge_006.png" width=70% height=70%>


    See the diff on the DiffMerge

    <!-- ![](https://github.com/rajivkanaujia/alphaworks/blob/master/images/diffmerge_007.png) -->

    <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/diffmerge_007.png" width=70% height=70%>


---
**Note**: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.