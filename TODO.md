# MrHyde TODO list #

## Commons ##
- [x] Create blank site method for mrhyde
- Improve and document mrhyde config options.
- Do not forget up to date the wiki
- Do not forget remove puts and backtraces
- TESTING

## Versions
### v0.2.0
- [x] Modify the site template: One with a complete jekyll, example, another with just Mr. Hyde assets.
- [x] Create 2 blank templates for subsite, one with own styles another with main styles
- [x] Renaming Blog by Site
- [x] The sass converter now look for the sass_dir in sources/_assets/.
- [x] Ensure js are read from sites directories.
- [x] Ensure coffee scripts can be read.
- [x] The root site must be like another jekyll site, it will be marked by default in confing like <mainsite> and its value must be the site folder name.
- [x] The default site is called 'main'. When the sample site is used, then by default is is configured like 'welcome' in _mrhyde.yml.
- [x] Modify site_template structure to adapt with the previous points.
- [x] Modifiy sources/sites to sources/_sites.
- [x] Make a liquid variable to run all sites within _sites folder.
- [x] Write about the app in the examples.
- [x] Check command options.
- [x] When building a subsite and no `site` dir exists then it''s mandatory build the main site.
- [x] Create the blank site option in new.
- [x] Add server command.
- [x] Review README.
- [x] Adapt command line messages.
- [x] Add command list to show all nested sites.
- [x] Add option to command list to show built and drafts sites
- [x] Add serve comman line.
- [x] Site listing testing

### v0.2.1
- [x] `build` shortcut for `site build`
- [x] `rm` shortcut for `site rm`
- [x] `list` add option `--draft` (will list for sites not built)
- [x] Optimized size of asset image of subsite template.
#### Issues
- [x] Option `--all` in command `build` is not working.
- [x] Building a blank site was causing an error.

### v0.3.0
- [x] Update Jekyll dependency to 3.1.1
- [x] Leave all resources in root folder (removed 'sources' folder)
- [x] Removing coffee files and coffee default converter.
- [x] Update doc/sample files in order to match the new behavior.
#### Issues
- [x] Check why when sample-full-site is created the confirmation output is shown twice.
- [x] `remove` command option `--all` is not working.
- [x] When a built site is removed main site might be built updated (rebuild).
- [x] Build command shows several times the Configuration file output when it builts nested sites.
- [x] Compile main site after all sites had been built is removing the nested built sites in destination folder.
- [x] Nested mrhyde posts are not being compiled.

### v0.3.1
- [x] MrHyde can be installed in the current directory 

### v0.4.0
- [x] Removed `_mrhyde.yml`, all settings are in `_config.yml`.
- [x] `keep_files` method added into `Site` class letting concatenate new files.
- [x] `--config` command option.
- [x] `--quiet` command option.
- [x] `--verbose` command option.

#### Issues
- [x] `--config` is not working fine combined `--all` options.
