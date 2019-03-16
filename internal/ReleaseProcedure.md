* [UPCXX nightly test results](http://upc-bugs.lbl.gov/upc_tests/index.php?date=newest&opt_dbg=both&branch=ALL&failtype_inc=Exclude&keyword_cnt=5&keyword%5B%5D=upcxx)

1. Update UPCXX_VERSION version number in src/upcxx.hpp 
    1. should be of the form: `YYYYMMPP` 
    1. Y and M represent numeric year and month of the release
    1. PP = patch number, starting at 0 for a "normal" (ie not hotfix) release
1. Update version info in utils/upcxx-run:load_args()
1. Update GASNet-EX spec version floor in `src/backend/gasnet/runtime_internal.hpp` and corresponding error message
1. Update ChangeLog + version info in README
1. Update nobs default URL to point at EX release tarball
1. Commit final guide PDF to docs/guide.pdf
    1. upload to berkeleylab/upcxx downloads area with name like `upcxx-guide-2017.9.0.pdf`
    1. TAG the [guide repo](https://bitbucket.org/berkeleylab/upcxx-prog-guide)
1. Commit final spec PDF to docs/spec.pdf
    1. upload to berkeleylab/upcxx downloads area with name like `upcxx-spec-V1.0-Draft4.pdf`
    1. TAG the [spec repo](https://bitbucket.org/berkeleylab/upcxx-spec)
1. Generate source release-candidate tarball (from git working dir)  
    Be sure to change version in the following:  
    `git archive --remote=origin develop --prefix=upcxx-2017.9.0/ --format=tar.gz --output=upcxx-2017.9.0.tar.gz`    
    Upload this release candidate to (private) berkeleylab/upcxx downloads area
1. Email local group to review the release-candidate  
1. Ask an ADMIN to grant you WRITE access to the 'master' branch
1. Merge to master (updating version below)  
    `git remote update`  
    `git checkout master`   
    `git pull --ff-only`  
    `git merge --no-ff -m 'Merge develop for 2017.9.0 release' origin/develop`    
    (push to a private fork on BitBucket or inspect locally with git log)    
    `git push origin master`  
1. Ask an ADMIN to revoke WRITE access to the 'master' branch
1. TAG master (updating version below)  
    `git tag -a -m 'UPC++ 2017.9.0 release' upcxx-2017.9.0 master`  
    `git push origin upcxx-2017.9.0`  
1. Generate final tarball - must come AFTER the previous step has pushed to remote  
    1. Same command as release candidate except "master" replaces "develop"  
    Be sure to change version in the following:  
    `git archive --remote=origin master --prefix=upcxx-2017.9.0/ --format=tar.gz --output=upcxx-2017.9.0.tar.gz`  
    1. Collect the md5sum for the generated tarball: `md5sum upcxx-2017.9.0.tar.gz`     
    1. Upload this final release to (public) berkeleylab/upcxx downloads area  
1. Generate an *offline* installer to match (again taking care to change the version):
    1. An archive command with a different prefix:  
    `git archive --remote=origin master --prefix=upcxx-2019.3.0-offline/ --format=tar --output=upcxx-2019.3.0-offline.tar`  
    1. Create the directory to contain the GASNet-EX tarball (MUST match the above `--prefix` exactly):  
    `mkdir -p upcxx-2019.3.0-offline/src/`
    1. Copy GASNet-EX tarball into directory you just created:  
    `cp GASNet-2019.3.0.tar.gz upcxx-2019.3.0-offline/src/`
    1. Add that to the offline installer tarball:  
    `tar -r -f upcxx-2019.3.0-offline.tar --owner=root --group=root upcxx-2019.3.0-offline/src/GASNet-2019.3.0.tar.gz`
    1. Compress:  
    `gzip -9 upcxx-2019.3.0-offline.tar`
    1. Upload this final release to (public) berkeleylab/upcxx downloads area  
1. Download the main (not "offline") tarball just uploaded into a different directory.    
    1. Run `md5sum` on the download and verify it matches the checksum from the previous step.    
    1. Extract the packaged git hash:    
    `gzip -cd upcxx-2017.9.0.tar.gz | git get-tar-commit-id`
    1. Validate the git hash matches the tip of master holding the release tag.
    1. Unpack the tarball and inspect the contents of README.md and src/upcxx.hpp for correct versioning.
1. Advance draft number and append ".dev" suffix on spec master branch in upcxx-spec.tex
1. Advance patch number in upcxx-prog-guide/Makefile   
1. Advance patch version number on develop branch in src/upcxx.hpp  
1. Change nobs URL back to collaborator-snapshot on develop 
1. Tag the develop branch to match the new content of src/upcxx.hpp  
    `git tag -a -m 'tagging YYYY.M.P for development' upcxx-YYYY.M.P develop`  
1. Push the previous several steps (substituting the correct version).  
    `git push origin develop upcxx-YYYY.M.P`
1. Review and revise the release announcement  
1. Navigate to the [wiki](https://bitbucket.org/berkeleylab/upcxx/wiki/browse/) and git clone it to your local system
1. Add any new publications (eg updated spec or guide) to  
    wiki/Publications.md  
    wiki/pagoda.bib  
    wiki/pubs/*.pdf  
1. Update all 3 issue trackers: add this release to Versions, next one to Milestones and as default Milestone    
1. Update NEWS and Download sections of wiki/Home.md with info on the new release download including links, moving old links to a new line in the Previous Releases section
1. Update wiki/{README.md,INSTALL.md,LICENSE.txt,docs/*} with files from the release, overwriting the version there. 
    Be sure to audit these changes before committing to look for information loss.
1. Audit {README,INSTALL}.md for links within the source tree (which will be broken on wiki) and de-link them
    1. Currently known:
    1. INSTALL.md:  example/prog-guide/Makefile
    1. Update this list after each audit
1. Push your wiki changes and audit everything on the live page, especially checking for broken links.
1. Add md5sum of each download (code, guide, spec) to announcement
1. Send the announcement
1. Add link to the archived announcement (see 1st step in mgmt goop below for how to get it) to the NEWS entry in the wiki and push it again
1. Ask Dan or Paul to update the [SourceForge download mirror](https://sourceforge.net/projects/gasnet/files/UPC%2B%2B/)
1. Bug Paul to install on NERSC, Dirac, Kotten, etc. ...

Post-release management goop  

1. Add URL of Google Groups announcement to the Milestone Memo
    1. Visit the [upcxx googlegroup page](https://groups.google.com/forum/#!forum/upcxx)
    1. Click on the announcement to view it
    1. Click the :arrow_down_small: to the right of the message date (says "More message actions" when you roll over)
    1. Select ":link: Link"
    1. Copy to your clipboard (Ctrl-C or command-C, as appropriate) 
    1. Paste into the .docx for the memo
1. Upload PDF (not .docx) of Milestone Memo as an attachment to [Milestone Reports](https://confluence.exascaleproject.org/display/STPM17/Milestone+Reports) page in Confluence
1. Add URL for the new Confluence Memo attachment to the footer of Milestone Highlight Slide
1. Attach PDF (not .pptx) of Milestone Highlight Slide as an attachment to [Milestone Reports](https://confluence.exascaleproject.org/display/STPM17/Milestone+Reports) page in Confluence
1. Update/add section to [Milestone Reports](https://confluence.exascaleproject.org/display/STPM17/Milestone+Reports) page with links to
    1. JIRA entry in the heading
    1. Memo attachment (uploaded a few steps earlier)
    1. Slide attachment (uploaded a few steps earlier)
    1. Code tarball
    1. Spec PDF
    1. Guide PDF
    1. Google Groups announcement
1. Perform a _second_ upload of the following two to JIRA Epic as attachments
    1. Milestone Completion Memo PDF
    1. Milestone Highlight Slide PDF
1. Finish the JIRA Epic by hitting `Workflow > Done`
1. Add links to the Confluence-attached Memo to Confluence Quarterly Report page below "Accomplishments / Milestones Delivered During This Period".  Past quarters show example.