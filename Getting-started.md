## Installing Mr. Hyde

The first thing you have to do is installing the gem and that gives you the command line tool `mrhyde`:

    gem install mr_hyde

or in your Gemfile file:

    gem 'mr_hyde', '~> 0.1.0'

## Creating a new Mr. Hyde Site

Once installed you can create a new Mr. Hyde site with the next command:

    mrhyde new folder_name

The above command generates the basic structure where you can begin to develop your new site. 

## Folder Structure

Once we have the root folder created, it will have the next content:

```shell
.
├── _mrhyde.yml
├── _config.yml
└── sources
```

* `_mrhyde.yml` can be defined the configuraions of Mr. Hyde.
* `_config.yml` will define the common configurations options for jekyll nested sites including the main site.
* `sources` contains all the files and assets which will be used to generate the final site.

### `sources` Folder

The sources folder contains has the next structure:

```shell
.
└── sources
    ├── _assets
    ├── _includes
    ├── _layouts
    ├── _sites
    └── welcome
```

* `_assets` contains all the commons assets that can be shared across all the site (main site and nested sites).
* `_includes` contains the commons partials. 
* `_layouts` are the templates which wraps the content no matter if is a post or a page.
* `_sites` contains all the nested sites which have the same structure than a jekyll site.
* `welcome` is the main site having the same structure than any jekyll site. By default this site is called _main_.

## Building

You can build all nested sites at once or one by one. The main site is built like nested sites but must re-build nested sites which were built (whithin `site` folder), this happens because when the main site is built then the `site` folder is removed.

The commands for building are:

```shell
mrhyde build
```
The above command builds the main site but if you want to build all nested sites along with the main site then you must add the `--full` option.

```shell
mrhyde site build site_name
```
It generates the content just for the site_name folder which must be within `sources/_sites` directory.

```shell
mrhyde site build --all
```
This command builds all the nested sites within `sources/_sites`.

## Removing a Site
You can remove a built site or completely with the next command:

```shell
mrhyde site rm site_name
```
The last snippet will remove the built site name from `site` directory.

```shell
mrhyde site rm --all
```
This command will remove all built sites.

```shell
mrhyde site rm --full site_name
```
The `--full` option ensures the built and source content are totally removed. **Take care with this command**.

You can use the `--all` and `--full` at the same time.

## List sites
The nested sites can be shown in the command line with the next command:

```shell
mrhyde list
```
The above command shows the sites whithin `sources/_sites`. If you want to show the nested built sites then:

```shell
mrhyde list --built
```

## Server
When developing a new site you want to see the results without deploying the content into a server so you can see the results once built executing the next command:

```shell
mrhyde serve
```
