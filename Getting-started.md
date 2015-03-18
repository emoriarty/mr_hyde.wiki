# Getting Started
 
The first thing you have to do is installing the gem and that gives you the command line tool `mrhyde`:

    gem install mr_hyde

or in your Gemfile file:

    gem 'mr_hyde', '~> 0.1.0'

Once installed you can create a new Mr. Hyde site with the next command:

    mrhyde new folder_name

The above command generates the basic structure where you can begin to develop your new site. The generated content is:

    _mrhyde.yml
    _config.yml
    sources

* `_mrhyde.yml` can be defined the configuraions of Mr. Hyde.

* `_config.yml` will define the common configurations options for jekyll nested sites including the main site.

* `sources` contain all the files and assets which will be built.
