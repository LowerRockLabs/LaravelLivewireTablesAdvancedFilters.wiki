# Laravel Livewire Tables Advanced Filters
Advanced filters for Rappasoft Laravel Livewire Tables v2.0 and above

Offering the following filters:
* Numeric Range Filter
* Date Range Filter
* Date Picker Filter
* Smart Select (Select2 Style)
* Component Filter (Under Development)

Demo Available Here:
[https://tabledemo.lowerrocklabs.com/](https://tabledemo.lowerrocklabs.com/)

Package is currently under active development & testing, please use caution when using in a production environment.

# Current Support Status
|        Filter     | Tailwind 3 | Tailwind 2 | Bootstrap 4 | Bootstrap 5 |
| :--- | :---: | :---: | :---: | :---: |
| Number Range      | &check;    | &check;    | &check;  | &check; |
| Date Range        | &check;    | &check;    | &check;  |  &check;  | 
| Date/Time Picker  | &check;    | &check;    | &check; |    &check;   | 
| SmartSelect       | &check;    | &check;    | &check; <br />(Styling Improvements)  |  &check; <br />(Styling Improvements)  |
| Component Filter  | Testing   | Testing | &cross;  | &cross;  |

# Laravel Support
| Version | Supported |
| :---: | :---: | 
| 8 | &cross;  |
| 9 | &check;  |
| 10 | &check;  |



This package uses Arr::map, which is not supported under Laravel 8.  If there is demand, then a version will be released supporting Laravel 8

# Installation
This package is available to be installed via Composer
```terminal
composer require lowerrocklabs/laravel-livewire-tables-advanced-filters
```