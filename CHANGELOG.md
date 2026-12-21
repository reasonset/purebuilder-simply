# CHANGELOG

## Version 3: Add Hooks, Theme, Initializer

### v3.10.0 2026-12-22

* Add `processor_config[:pandoc]`

### v3.9.0 2026-11-06

* Add `page_url_external` to frontmatter set by system.

### v3.8.0 2026-03-19

* Changed so that autobless is not executed when `draft: yes` is set, and the system does not check whether a title has been provided
* Added `pbsimply_exclude` as a synonym for `draft` to exclude items from being processed by `pbsimply`
* Add a `.pbsimply-exclude` file to specify items to exclude from pbsimply's processing

### v3.7.0 2026-02-06

* Specifying `eruby_lib` enables selection of either erubis or erubi as the eRuby processor.
* Specifying `erb_time_mode` enables trim_mode specification when using `ERB` as the eRuby processor.
* By including the `PBSimply::ERuby` module, which includes `ERB::Util`, you can use `ERB::Util` helper functions and additional helper functions (e.g., `#iso8601`) within eRuby templates.
* Replace lines starting with `%` with the `<% ... %>` format so that the `.accsindex.yaml` file can be interpreted by `Erubis` or `Erubi`.
* Enable the use of Liquid and Mustache as template engines
* Fix commonmarker options

### v3.6.2 2026-01-10

* Small bug fix.

### v3.6.1 2026-01-01

* Fix bug: Ensured that DocumentError is referenced correctly.
* Fix bug: Configured to skip non-regular files during directory processing

### v3.6.0 2025-12-25

* Commonmarker support update to Commonmarker 2.6.0. *This change has potentially incompatibility.*
* Support for generating `.pbsimply.yaml` using eRuby
* Support for the `rbmdlib` theme processor, which can be deployed to `kramdown`, `redcarpet`, and `cmark` processor themes
* Better error handling
    * Now PBSimply library raises sub-class of `PBSimply::PBSimplyError` instead of `Kernel.abort`
    * This change is friendly to software that uses PureBuilder Simply as a library.

### v3.5.1 2025-12-14

* Fix new bugs in v3.5.0
    * Autobless fails if index database has wrong timestamp or date
    * Failing generate ACCS index
    * Outfile option was not work

### v3.5.0 2025-12-10

* Add `--preflight` option.
* Add `--only-accs` option.

### v3.4.2 2025-11-20

* Explicitly load the `set` for prior to Ruby 3.2

### v3.4.1 2025-11-05

* Fix bug: Fixed an issue where documents skipped during processing would lose content set by bless.

### v3.4.0 2025-09-25

* `.meta.${filename}.yaml` or `.meta.${filename}.yml` can be used in addition to `.meta.${filename}` as separated metadata.
* README to refer to the portal site.
* Add `unicode_normalize` option
* Add `skip_update` option
* Add config checker
* Update template config file
* Use `$stderr` instead of `STDERR`
* Add `commonmarker_options` configuration.
* Add `index.md` to `_pandoc_base`
* Fix CSS pathes in `_pandoc_base`

### v3.3.2 2025-07-12

* Fixed ACCS integration to ensure auto-generated frontmatter uses `index.html` as exception

### v3.3.1 2024-12-02

* Add user contibution theme submodule

### v3.3.0 2024-11-25

* Add JSON out feature
* Add theme feature
* Add cooldark and paper theme

### v3.2.2 2024-03-30

* Add auto document root finding

### v3.2.1 2024-03-30

* Propagate config to hooks
* Add `pandoc_command` configuration
* Delete Post Generate plug-in sample
* `Marshal` DocDB opens file with binary mode (Windows compatible)

### v3.2 2023-10-28

* Add `pbsimply-init` command
* usr env(1) for pbsimply-testserver

### v3.1 2023-10-16

* Fix about Hooks
* Add `$pbsimply_currentdoc` and `$pbsimply_filename` environment variables
* Add `#cmd` and `#filter` to Hooks timing object

### v3.0.2 2023-10-15

* Fix detecting update
* Add configuration for detecting update.

### v3.0 2023-10-10

* Single mode improvement and bug fix
* Big refactoring
* Remove unused code
* Extend Hooks feature
* Find deleted article
* Add `auto_delete` option
* **Pre/Post plugins are now deprecated**
* Add `dest_path`, `normalized_docdir`, `normalized_docpathz` to frontmatter
* Fix `$pbsimply_indexes`, `$pbsimply_frontmatter` variable werenot working
* Add `$pbsimply_working_dir` environment variable
* Fix `unsafe_load` problem in YAML docdb
* Support `RDoc` in `_docformat` frontmatter
* Update request Ruby version in README 2.3 to 3.0 (Actual required >=2.6 at least for endless range)

## Version 2: Multiple document engines, Windows support.

### v2.2 2023-08-22 (dev only)

**INCONPARTIBLE CHANGES!!!**

* Add Hooks feature
* Update single mode features
* *Use temporary directory for processing data instead of root directory*

### v2.1 2022-06-26 (dev only)

* Add exporting article index feature
* Add `rst2html5` (docutils) support.
* Use tempdir for defaultfiles, frontmatter and current document.

### v2.0 2022-01-02

* Support multiple (RDoc, RDoc/Markdown, Kramdown, Redcarpet, Commonmarker) processors
* Fix bug when single mode
* Change filename
* Support RubyGems

## Version 1: Simple website generator with Pandoc

## v1.15 2022-01-01

* Support `-X` option
* Support separated metadata file
* Fix `ERb.new` arguments

## v1.14.1 2021-03-03

* Enable YAML DBStyle

## v1.14 2020-08-17

* Add `yaml` to `dbstyle`
* Add documents for PureBuilder Simply on Windows.

## v1.13 2020-04-03

* Delete `blogmode` and `accs_order` support in `@index`
* Add default built-in `.accsindex.erb`, and add configurations `accs_across_category` and `accs_sort_by`.
* Add tutorial documents.
* Fix sample `.accsindex.erb`.
* Delete `util` (not worked).

## v1.12 2020-03-22

**INCONPARTIBLE CHANGES!!!**

* Add automatic blessing methods.
* Change specific environment variables in pre/post plugins and blessing command.
* Use `Oj` instead of `JSON` if avilable.

## v1.11.4 2020-03-20

* Improve calculating.
* Some timing probrem are solved.

## v1.11.3 2020-03-18

* Fix bug: Skipped save to indexes DB when ACCS enabled.

## v1.11.2 2020-03-18

* Fix update checking on JSON db mode.
* rename `parse_frontmatter` to `proc_dir`.
* Fix sample `.pbsimply.yaml` file.

## v1.11.1 2020-03-17

* Bless after all indexes stored.
* Find modify with any frontmatter modified.

## v1.11 2020-03-17

Add JSON support.

* Add `dbstyle` in configuration.
* Blessing with external command.

## v1.10 2020-03-17

**INCONPARTIBLE CHANGES!!!**

* Delete `-A` (ACCS Processing) option.
* Processing ACCS automatically.
* ACCS Documents directory must have `.accs.yaml` file.
* Support `PureBuilder::ACCS::BLESS` Blessing proc in blessing script.
* Support `PureBuilder::ACCS::DEFINITIONS[:next]` and `PureBuilder::ACCS::DEFINITIONS[:prev]` procs in blessing script.
* Delete `pbsimply-accsindex.rb`
* Call blessing procs with `frontmatter, self`.
* Change timing to bless.

## v1.9 2020-03-11

* *Add "Blessing" function.*

## v1.8.1 2020-02-26

* Add commandline options (`-o`, `-m`, `-I`, `-A`)
* Fix ACCS system (to use `pbsimply-pandoc.rb` command).

## v1.8 2020-02-25

**INCONPARTIBLE CHANGES!!!**

* Change to use `defaults` and `metadata-file`. Now PureBuilder Simply requires Pandoc >= 2.8.
* Add metadata `timestamp_str`.
* Add some metadata about timestamp and encoded value.

NOW `pandoc_additional_options` IS MERGED INTO `defaults`. IT IS NOT COMMANDLINE OPTION.

## v1.7 2019-10-23

* Change test server's default port 80 to 8000.
* Converted timestamp uses dete if timestamp isn't defined.
* Add and rearrange sample docs.
* Directly execute plugins if it is executable, or call with script engine if known extension.

## v1.6.1 2019-10-21

* More additional meta data support. (timestamp)
* Bug fix: wrong behavior on `-f` option.

## v1.6 2019-10-13

* Additional meta data support.
* Auto creating target directory.
* Force update mode.
* Support command line options.
* Bug fix: Post plugins didn't work in single mode.

## v1.5 2018-08-14

* CHANGE LICENSE BSD 3-clause TO APACHE LICENSE 2.0
* Move document sample files to docroot-sample directory.
* New template and CSS files.
* Add JavaScript plugins.

## v1.4.5 2018-08-12

* Add Japanese README.

## v1.4.4 2018-08-06

* Plugins can access subdirectory path with pbsimply_subdir environment variable.

## v1.4.3 2018-08-02

* Keep plugin order.

## v1.4.2 2018-07-22

* Read .accsindex.erb on ACCS directory instead of the file on document root.

## v1.4.1 2018-07-09

* Meta data give to pandoc with argument when ReST + docinfo for multiple element
* Add support docinfo term characters `-` and `_`.

## v1.4 2018-07-07

* Process temporary file instead of real document file.
* Support draft metadata. if draft is true, skip processing document.
* Add _docformat to doc metadata.
* Support $pbsimply_doc_frontmatter environment variable.
* Change $pbsimply-indexes to $pbsimply_indexes
* Add support Pre plugins.

## v1.3 2018-05-20

* More suitable support for ReSTreuctured Text's docinfo.
* Commented out adding parsed metadata to commandline function.
  This feature is not necessary because Pandoc understand metadata right anyway.

## v1.2.1 2018-02-21

* .accs_index.rbm is added index file list.
* Support Array metadata.

## v1.2 2018-02-07

* Support docinfo in ReST
* Skip if filename start with `draft-`
* Delete entry in indexes if not exist.
