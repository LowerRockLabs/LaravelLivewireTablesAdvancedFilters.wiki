### Date Range Filter
Flatpickr Filter with a configurable Minimum/Maximum value, provides two values to the filter() function () in the form of an array.
![Date Range Filter](https://github.com/LowerRockLabs/LaravelLivewireTablesAdvancedFilters/blob/develop/docs/images/DateRange-Single.png)
![Date Range Filter](https://github.com/LowerRockLabs/LaravelLivewireTablesAdvancedFilters/blob/develop/docs/images/DateRange-RangeSelected.png)

Include the class after your namespace declaration
```php
use LowerRockLabs\LaravelLivewireTablesAdvancedFilters\DateRangeFilter;
```

In the filters() function in your data table component:
```php
DateRangeFilter::make('Created Date')
->filter(function (Builder $builder, array $dateRange) {
    $builder->whereDate('created_at', '>=', $dateRange['minDate'])->whereDate('created_at', '<=', $dateRange['maxDate']);
}),
```

#### Configuration Options
Sensible defaults can be set within the configuration file.  However, the following variables can be set on a per-filter basis.  You can set as many or as few configuration options as you like, the remainder will be set to the default from the configuration file.

```php
DateRangeFilter::make('Created Date')
->config([
    'altFormat' => 'F j, Y', // The date format to be displayed once a date is selected
    'ariaDateFormat' => 'F j, Y', // The date format to be displayed for screen-readers
    'dateFormat' => 'Y-m-d', // The date format to be returned for use in the filter
    'earliestDate' => '2022-01-01', // The earliest date permitted, this is not required
    'latestDate' => date('Y-m-d') // The latest date permitted, this is not required
])
->filter(function (Builder $builder, array $dateRange) {
    $builder->whereDate('created_at', '>=', $dateRange['minDate'])
    ->whereDate('created_at', '<=', $dateRange['maxDate']);
}),
```
# Demo
![DateRange](https://user-images.githubusercontent.com/104938042/224858674-6696d7cb-4a5c-4d66-8fd6-bee0c80ff455.gif)
