* [UPCXX nightly test results](https://upc-bugs.lbl.gov/upc_tests/index.php?date=newest&opt_dbg=both&branch=ALL&failtype_inc=Exclude&keyword_cnt=5&keyword%5B%5D=upcxx)

1. Update UPCXX_VERSION and UPCXX_SPEC_VERSION definitions in src/upcxx.hpp 
    1. should be of the form: `YYYYMMPP` 
    1. Y and M represent numeric year and month of the release
    1. PP = patch number, starting at 0 for a "normal" (ie not hotfix) release
    1. PP should be zero for UPCXX_SPEC_VERSION 
1. Update version info in utils/upcxx-run:load_args()
1. Update GASNet-EX spec version floor in `src/backend/gasnet/runtime_internal.hpp` and corresponding error message
1. Update ChangeLog + version info in README
1. Update nobs default URL to point at EX release tarball. This should look like: 
     `https://upcxx.lbl.gov/third-party/GASNet-YYYY.MM.tar.gz`    
   Note the https, URI and lack of patch number.
1. Login to upcxx.lbl.gov webserver and update `/var/www/upcxx/third-party/.htaccess` with the new GEX release
1. Commit final guide PDF to docs/guide.pdf
    1. validate tech report number and version number on the cover and PDF metadata are correct
    1. upload to berkeleylab/upcxx downloads area with name like `upcxx-guide-2017.9.0.pdf`
    1. TAG the [guide repo](https://bitbucket.org/berkeleylab/upcxx-prog-guide)
1. Commit final spec PDF to docs/spec.pdf
    1. validate tech report version number on the cover is correct
    1. validate UPCXX_SPEC_VERSION and the matching version on the cover and PDF metadata 
    1. upload to berkeleylab/upcxx downloads area with name like `upcxx-spec-V1.0-Draft4.pdf`
    1. TAG the [spec repo](https://bitbucket.org/berkeleylab/upcxx-spec)
1. Generate source release-candidate tarball (from git working dir)  
    1. Run the follow command in the git working directory:    
    `env REPO=origin BRANCH=develop utils/release.sh`   
    1. Confirm the final output matches the expected version numbers.    
    1. Upload this release candidate to a private download area (e.g. private fork with group access)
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
1. Generate final tarballs - must come AFTER the previous step has pushed to remote  
    1. Run the follow command in the git working directory  
        `env REPO=origin BRANCH=master utils/release.sh`   
        Confirm the final output matches the expected version numbers. 
    1. Validate the git hash matches the tip of master holding the release tag.  
    1. Collect the md5sum for the generated tarball (at end of the output).  
    1. Upload these final tarbals to (public) berkeleylab/upcxx downloads area.  
1. Download the main (not "offline") tarball just uploaded into a different directory.    
    1. Run `md5sum` on the download and verify it matches the checksum from the previous step.    
    1. Extract the packaged git hash:    
    `gzip -cd upcxx-2017.9.0.tar.gz | git get-tar-commit-id`
    1. Validate the git hash matches the tip of master holding the release tag.
    1. Unpack the tarball and inspect the contents of README.md and src/upcxx.hpp for correct versioning.
1. Advance draft number and append ".dev" suffix on spec master branch in upcxx-spec.tex
1. Advance patch number in upcxx-prog-guide/Makefile   
1. Advance patch version number on develop branch in src/upcxx.hpp  
1. Change nobs URL back to `https://gasnet-bugs.lbl.gov/nightly/unlisted/GASNet-stable.tar.gz` on develop 
1. Tag the develop branch to match the new content of src/upcxx.hpp  
    `git tag -a -m 'tagging YYYY.M.P for development' upcxx-YYYY.M.P develop`  
1. Push the previous several steps (substituting the correct version).  
    `git push origin develop upcxx-YYYY.M.P`
1. Tag the **upcxx-extras** repo to record the release point:
    `git tag -a -m 'tagging YYYY.M.P for development' upcxx-YYYY.M.P develop`    
    `git push origin upcxx-YYYY.M.P`
    1. Consider also merging upcxx-extras develop branch to master, and tagging as `upcxx-extras-YYYY.MM.DD`
1. Review and revise the release announcement  
1. Navigate to the [wiki](https://bitbucket.org/berkeleylab/upcxx/wiki/browse/) and git clone it to your local system
1. Add any new publications (eg updated spec or guide) to  
    wiki/Publications.md  
    wiki/pagoda.bib  
    wiki/pubs/*.pdf  
1. Update the [GASNet-EX version table](http://upcxx.lbl.gov/wiki/GASNet-EX%20Version%20Table) in the wiki
1. Update all 3 issue trackers: add this release to Versions, next one to Milestones and as default Milestone    
1. Update NEWS and Download sections of wiki/Home.md with info on the new release download including links, moving old links to a new line in the Previous Releases section
1. Run the script `wiki/internal/import-release.sh` to import the documentation from the release, overwriting the corresponding files in the working copy.
    Be sure to audit the changes before committing to look for information loss.
1. Push your wiki changes and audit everything on the live page, especially checking for broken links.
1. Add md5sum of each download (code, guide, spec) to announcement
1. Send the announcement to upcxx@googlegroups.com, upcxx-announce@lbl.gov
1. Add link to the archived announcement (see 1st step in mgmt goop below for how to get it) to the NEWS entry in the wiki and push it again
1. Ask Dan or Paul to update the [SourceForge download mirror](https://sourceforge.net/projects/gasnet/files/UPC%2B%2B/)
1. Bug Paul to install on NERSC, Dirac, Kotten, etc. ...

Post-release management goop  

1. Add URL of Google Groups announcement to the Milestone Memo
    1. Visit the [upcxx-announce googlegroup page](https://groups.google.com/a/lbl.gov/forum/#!forum/upcxx-announce)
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