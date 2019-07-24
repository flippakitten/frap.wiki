Have a look at the [Roadmap](https://github.com/flippakitten/frap/wiki/Roadmap) for an idea of what's coming up in next.  

**Version 0.1.1**
* Excluded docs folder to make gem 13kb (instead of 3mb 😱)

**Version 0.1.0 (YANKED: GEM was 2.99MB due to Jekyll for gh pages)**
* Removed `slidy` dependency
  * Created ERB templates for flutter setup
  * Handle file adding and removal using Thor
* Refactored CreateApp class a bit
* Added `frap --version` command

**Version 0.0.5 (YANKED: GEM was 2.99MB due to Jekyll for gh pages)**
* Added Thor - http://whatisthor.com/
* Add some specs
* Added a config file for the app using ERB templates (will be used for validation in upcoming releases)
* generator skeleton and proposed usage

**Version 0.0.3**
* Add another test
* Use `rails new app_name --api -T` to allow people to choose specific tests
* extract CreateApp class
* Update Ruby version to 2.6.1

**Version 0.0.2**
* Rename gem due to typo-protected gem: grape
* Implement `frapp new` using Rails, Flutter and Slidy

**Version 0.0.1 (Yanked due to error)**
* Basic implementation using rails, flutter and slidy to generate skeleton