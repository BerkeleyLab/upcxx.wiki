# WARNING: Has not been fully updated for github hosting

* [UPCXX nightly test results](https://upc-bugs.lbl.gov/upc_tests/index.php?date=newest&opt_dbg=both&branch=ALL&failtype_inc=Exclude&keyword_cnt=5&keyword%5B%5D=upcxx)

1. Verify that GitLab/pushbuild CI is passing on all supported platforms
    1. Manually run the following non-standard GitLab experiments:
         1. Single-rank `CI_RANKS=1`
         1. Any high-risk non-default configure options not covered in GitLab, eg
              1. GASNet release used in previous UPC++ release: `--with-gasnet=https://bitbucket.org/berkeleylab/gasnet/downloads/GASNet-YYYY.M.P.tar.gz`
              1. `--disable-ccs-rpc`
              1. `--enable-discontig-ranks`
         1. dev-check all the "exhaustive" compiler groupings, to maximize compiler version coverage
         1. dev-check all the "std-cxxNN" groups
    1. Any test failures should have corresponding triaged issues, with workarounds whenever possible
1. Valgrind check for memory leaks in GPU tests on dirac CX5: (not covered by GitLab)
    * `module purge`
    * `module load cuda valgrind gcc/11.4.0`
    * `configure --enable-valgrind --enable-cuda`
    * `make -j16 all`
    * `env UPCXX_VERBOSE=1 UPCXX_OVERSUBSCRIBED=1 OMP_NUM_THREADS=1 TEST_ARGS_PERSONA_EXAMPLE=100 make -j16 dev-check-debug NETWORKS=smp RUN_WRAPPER='timeout -k 15m 10m $(VALGRIND_WRAPPER)' NO_TESTS=neg-`
   * Any leaks should be triaged and fixed or annotated as known issues. Currently includes:
         1. `test-issue478-*`: Issue #536 
1. Update UPCXX_VERSION and UPCXX_SPEC_VERSION definitions in src/version.hpp 
    1. should be of the form: `YYYYMMPP` 
    1. Y and M represent numeric year and month of the release
    1. PP = patch number, starting at 0 for a "normal" (ie not hotfix) release
    1. PP should be zero for UPCXX_SPEC_VERSION 
1. Update version info in utils/upcxx-run:load_args()
1. Update feature macros to match specified value in spec AND impl:
    1. UPCXX_KIND_CUDA
    1. UPCXX_KIND_HIP
    1. UPCXX_KIND_ZE
1. Update GASNet-EX spec version floor in `src/backend/gasnet/runtime_internal.hpp` and corresponding error message
1. Update ChangeLog 
    1. Review list of commits looking for any user-facing bug-fixes, improvements or breaking changes not represented
    1. Sort issue list by issue number
    1. If needed, update spec links for past release sections.  Specifically, if `docs/spec.pdf` is being updated for this release, then older "conforms to" sections need to change to point to versioned PDFs in `https://github.com/BerkeleyLab/upcxx/wiki/pubs/` (non-browsable directory).
    1. Insert excerpt of recent GASNet-EX improvements impacting UPC++
1. Update configure default URL to point at EX release tarball. This should look like: 
     `https://gasnet.lbl.gov/EX/GASNet-YYYY.M.P.tar.gz`    
   Note the https and host
1. Commit final guide PDF to docs/guide.pdf: 
    1. **iworld** is our canonical `pandoc` system for guide publication
    1. validate tech report number and version number on the cover and PDF metadata are correct
    1. guide and spec publication date should NOT be identical, to avoid nondeterministic rendering in publication lists with unstable date sorts, report guide publication date one day earlier if needed.
    1. Post HTML version to a private location and run a [W3C link check](https://validator.w3.org/checklink) to validate internal linkage (ignore warnings about "data URIs")
    1. upload to berkeleylab/upcxx downloads area with name like `upcxx-guide-2017.9.0.pdf`
    1. TAG the guide repo
    1. Advance patch number in upcxx-prog-guide/Makefile   
1. Commit final spec PDF to docs/spec.pdf
    1. validate tech report version number on the cover is correct
    1. validate UPCXX_SPEC_VERSION and the matching version on the cover and PDF metadata 
    1. upload to berkeleylab/upcxx downloads area with name like `upcxx-spec-2017.9.0.pdf`
    1. TAG the spec repo
    1. Advance draft number and append ".dev" suffix on spec master branch in upcxx-spec.tex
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
    `git merge --no-ff --no-log -m 'Merge develop for 2017.9.0 release' origin/develop`    
    (push to a private fork on BitBucket or inspect locally with git log)    
    `--no-log` **ensures we don't get spurious issue tracker updates from issues mentioned in the auto-generated log**     
    `git push origin master`  
1. Ask an ADMIN to revoke WRITE access to the 'master' branch
1. TAG master (updating version below)  
    `git tag -a -m 'UPC++ 2017.9.0 release' upcxx-2017.9.0 master`  
    `git push origin upcxx-2017.9.0`  
1. Generate final tarball - must come AFTER the previous step has pushed to remote  
    1. Run the follow command in the git working directory  
        `env REPO=origin BRANCH=master utils/release.sh`   
        Confirm the final output matches the expected version numbers. 
    1. Validate the git hash matches the tip of master holding the release tag.  
    1. Collect the md5sum for the generated tarball (at end of the output).  
    1. Upload the final tarball to (public) berkeleylab/upcxx downloads area.  
1. Download the tarball just uploaded into a different directory.    
    1. Run `md5sum` on the download and verify it matches the checksum from the previous step.    
    1. Extract the packaged git hash:    
    `gzip -cd upcxx-2017.9.0.tar.gz | git get-tar-commit-id`
    1. Validate the git hash matches the tip of master holding the release tag.
    1. Unpack the tarball and inspect the contents of src/version.hpp and utils/upcxx-run:load_args() for correct versioning.
1. Advance patch version number on develop branch in src/version.hpp and utils/upcxx-run:load_args()
1. Change configure URL back to `https://gasnet-bugs.lbl.gov/nightly/unlisted/GASNet-stable.tar.gz` on develop 
1. Tag the develop branch to match the new content of src/version.hpp  
    `git tag -a -m 'tagging YYYY.M.P for development' upcxx-YYYY.M.P develop`  
1. Push the previous several steps (substituting the correct version).  
    `git push origin develop upcxx-YYYY.M.P`
1. Tag the **upcxx-extras** repo to record the release point:
    `git tag -a -m 'tagging YYYY.M.P for development' upcxx-YYYY.M.P develop`    
    `git push origin upcxx-YYYY.M.P`
    1. Consider also merging upcxx-extras develop branch to master, and tagging as `upcxx-extras-YYYY.MM.DD`
1. Review and revise the release announcement  
1. Navigate to the [wiki](https://github.com/BerkeleyLab/upcxx/wiki/) and git clone it to your local system
1. Add any new publications (eg updated spec or guide) to  
    wiki/Publications.md  
    wiki/pagoda.bib  
    wiki/pubs/*.pdf  
1. OBSOLETE: Update the [GASNet-EX version table](http://upcxx.lbl.gov/wiki/GASNet-EX%20Version%20Table) in the wiki
1. Update all 3 issue trackers: add this release to Versions, next one to Milestones and as default Milestone    
1. Update NEWS and Download sections of wiki/Home.md with info on the new release download, including links
1. Update NEWS and Previous Releases sections of wiki/Events.md, with info on the new and previous releases, respectively
1. Run the script `wiki/internal/import-release.sh` to import the documentation from the release, overwriting the corresponding files in the working copy.
    1. `git add` any new documents and remove any obsolete ones
    1. Audit the changes before committing to look for information loss.
1. Push your wiki changes and audit everything on the live page, especially checking for broken links.
    1. Upload new guide HTML to upcxx.lbl.gov:docs/html
        1. update the guide.html symlink
        2. add new file to CVS
        3. cvs up this directory and upcxx directory on the backup webservers
    1. Ask Dan to run deadlinkchecker scan on the updated site
    1. Run an [W3C link check on the guide](https://validator.w3.org/checklink?uri=https%3A%2F%2Fupcxx.lbl.gov%2Fdocs%2Fhtml%2Fguide.html&hide_redirects=on&hide_type=all&depth=&check=Check) to validate internal linkage (ignore warnings about "data URIs")
    1. Run an [W3C link check on the FAQ](https://validator.w3.org/checklink?uri=https%3A%2F%2Fgithub.com%2FBerkeleyLab%2Fupcxx%2Fwiki%2FFAQ&hide_redirects=on&hide_type=all&depth=&check=Check) to validate anchor linkage to the guide
    1. Run an [W3C link check on INSTALL](https://validator.w3.org/checklink?uri=https%3A%2F%2Fgithub.com%2FBerkeleyLab%2Fupcxx%2Fwiki%2FINSTALL&hide_redirects=on&hide_type=all&depth=&check=Check) to validate anchor linkage
1. Add md5sum of each download (code, guide, spec) to announcement
1. Send the announcement
    To: upcxx@googlegroups.com, upcxx-announce@lbl.gov
    Bcc: pagoda@lbl.gov
    Reply-to: gasnet-staff@lbl.gov
1. Ask Dan or Paul to update the [SourceForge download mirror](https://sourceforge.net/projects/gasnet/files/UPC%2B%2B/)
1. Bug Paul to install on systems at NERSC, OLCF, ALCF and on local systems
1. Bug Dan to update the UPC++ Spack package
1. Update this list

Post-release management goop  

1. Generate short URL for the Google Groups announcement
    1. Visit the [upcxx-announce googlegroup page](https://groups.google.com/a/lbl.gov/g/upcxx-announce)
    1. Click on the announcement to view it
    1. Click the :arrow_down_small: to the right of the message date (says "More message actions" when you roll over)
    1. Select ":link: Link"
    1. Copy to your clipboard (Ctrl-C or command-C, as appropriate) 
    1. Generate a `go.lbl.gov/upcxx-YYYY_M_P` short URL from this long hairy URL

Archival ECP goop:

1. Attach PDF (not .pptx) of Milestone Highlight Slide as an attachment to page in Confluence: confluence.exascaleproject.org/display/STPM17/Milestone+Reports
1. Update/add section to Milestone Reports page with links to
    1. JIRA entry in the heading
    1. Slide attachment (uploaded a few steps earlier)
    1. Google Groups announcement go.lbl.gov link
1. Perform a _second_ upload of the following to JIRA Epic as attachment(s):
    1. Milestone Highlight Slide PDF
    1. Any supporting evidence described in the Execution Plan that is not included inline in the drafted closure text
1. Finish the JIRA Epic by hitting `Workflow > Done`
    1. Paste in the drafted Milestone closure text, which should include the Google Groups announcement bit.ly link
1. Add links to the Confluence Quarterly Report page below "Accomplishments / Milestones Delivered During This Period".  Past quarters show examples.
    1. Using Create Link and Search will let you find the slide PDF uploaded earlier
1. Update NEWS on top-level Pagoda Confluence page
