I've had loads of duplicate places in my Arc database, due to a mix of causes: messy imported Moves data, potential bugs in earlier arc versions...

My goal is to eradicate duplicate places by merging all visits into one leading place.
Multiple approaches are required to identify all duplicates, which I will list here.

## Find exact matches by Name & Coordinates
For some reason, many places existed three times in my database.

``` 
key = `${place.content.name}_${place.content.center.latitude}_${place.content.center.longitude}`;
``` 

## Multiple Places for one Foursquare-Place
* Only consider places with a mapped `foursquareVenueId`.
* Goal is to have one place per `foursquareVenueId`.

``` 
key = place.content.foursquareVenueId;
``` 

## Fuzzy-match places by rounded coordinates
* Requires manual review
```
key = `${place.content.center.latitude.toFixed(5)}_${place.content.center.longitude.toFixed(5)}`;
```