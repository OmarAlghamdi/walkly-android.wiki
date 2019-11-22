# Distance Utility
The distance utility is used by activities to get updates of the walked distance calling Google Fit API

## Packages & Classes
**Package**: `utilities` <br>
**Class**: `DistanceUtil`

## How to use it
- create variable to hold it in you activity
- instantiate it in `onCreate()` callback
- constructor takes four parameters
    - `Activity`: the activity
    - `Long`: start time of reading the distance
    - `Long`: the interval between updates
    - `MutableLiveData<Float>`: observable float (the distance)
- observe the observable and set its call back
- in `onPause()` callback call `stopUpdates()` on the distance utility
- in `onResume()` callback call `StartUpdates()` on the distance utility
