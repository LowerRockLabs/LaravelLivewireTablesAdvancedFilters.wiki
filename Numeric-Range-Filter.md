Filter with a configurable Minimum/Maximum value, provides two values to the filter() function.

All colours are customisable via the config.

| Light Theme Examples | Dark Theme Examples |
|--|--|
| ![Number Range Filter](https://github.com/LowerRockLabs/LaravelLivewireTablesAdvancedFilters/blob/develop/docs/images/NumberRangeFilter-Light.png)  | ![Number Range Filter](https://github.com/LowerRockLabs/LaravelLivewireTablesAdvancedFilters/blob/develop/docs/images/NumberRangeFilter.png) |


# Usage
Include the class after your namespace declaration and standard Rappasoft filters
```php
use LowerRockLabs\LaravelLivewireTablesAdvancedFilters\NumberRangeFilter;
```

In the filters() function in your data table component:
```php
NumberRangeFilter::make('Age')
    ->options(
        [
            'min' => 10,
            'max' => 100
        ])
    ->filter(function (Builder $builder, array $numberRange) {
            $builder->where('age', '>=', $numberRange['min'])
               ->where('age', '<=', $numberRange['max']);
    }),
```

# Examples

## Basic
Assuming that no modification has been made to the Configuration file
```php
NumberRangeFilter::make('Win Percentage')
    ->filter(function (Builder $builder, array $numberRange) {
            $builder->where('win_percentage', '>=', $numberRange['min'])
               ->where('win_percentage', '<=', $numberRange['max']);
    }),
```

![Default](https://github.com/LowerRockLabs/LaravelLivewireTablesAdvancedFilters/blob/develop/docs/images/numericRange/numericRange_Default.png)

## With Minimum & Maximum Values
This will restrict to only allow selection of a value between 21 and 120.

```php
NumberRangeFilter::make('Age')
    ->config([
      'minRange' => '21',
      'maxRange' => '120',
      'suffix' => ''
    ])
    ->filter(function (Builder $builder, array $numberRange) {
            $builder->where('age', '>=', $numberRange['min'])
               ->where('age', '<=', $numberRange['max']);
    }),
```

![With Min/Max Range](https://github.com/LowerRockLabs/LaravelLivewireTablesAdvancedFilters/blob/develop/docs/images/numericRange/numericRange_MinMaxRange_Suffix.png)

# Dependencies
This depends on custom CSS, which can be included in your component by using one of three "numberRange.cssInclude" configuration options below.

## Option 1 - Included within the blade
Config - set numberRange.cssInclude to "inline"

## Option 2 - Included from a minified file
This requires publishing the CSS files:

```php
php artisan vendor:publish livewiretablesadvancedfilters-css
```

Config - set numberRange.cssInclude to "include"

## Option 3 - Included as part of your WebPack/Vite/Bundle
Config - set numberRange.cssInclude to "none"

Add the following to your app.js file.
```js
import '../../vendor/lowerrocklabs/laravel-livewire-tables-advanced-filters/resources/css/numberRange.min.css';
```


# Demo
![NumberRangeFilter](https://user-images.githubusercontent.com/104938042/224857761-c06580c9-9357-4b45-a230-b5b0d5724473.gif)
