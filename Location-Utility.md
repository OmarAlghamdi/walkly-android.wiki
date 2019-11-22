# Location Utility
The location utility is used by activities to get updates of the location of the phone using GPS

## Packages & Classes
**Package**: `utilities` <br>
**Class**: `LocationUtil`

## How to use it
- create variable to hold it in you activity
- instantiate it in `onCreate()` callback
- constructor takes three parameters
    - `Activity`: the activity
    - `Long`: the interval between updates (not exact)
    - `Long`: the shortest interval between updates (exact) <br>
    [more on one the intervals here](https://developers.google.com/android/reference/com/google/android/gms/location/LocationRequest.html#setInterval(long))
- call `readLocation()`. it takes one parameter
    - `MutableLiveData<Location>`: observable location you create
- observe the observable and set its call back
- in `onPause()` callback call `stopLocationUpdates()` on the location utility
- in `onResume()` callback call `StartLocationUpdates()` on the location utility
