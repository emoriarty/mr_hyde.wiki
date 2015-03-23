# MrHyde TODO list #

## Commons ##
- [ ] Create blank site method for mrhyde
- [ ] Improve and document mrhyde config options.
- [ ] Do not forget about wiki
- [ ] Do not forget remove puts and backtraces
- [ ] Adapt testing

## Branch "server" 
### v.0.2.0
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

### v.0.2.1
- [ ] `site rm` command has to ask if you want to delete the site.
- [ ] `site rm` might have `--force` option if the user wants to prevent being asked.
- [ ] `build` shortcut for `site build`
- [ ] `rm` shortcut for `site rm`
- [ ] `list` add option `--draft` (will list for sites not built)
#### Bugs
- [ ] option `--full` in command `build` is not working

### v.0.2.2
- [ ] `serve` command might have the `--watch` option
