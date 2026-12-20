# go-dms
A small library for converting Decimal Degrees to Degrees, Minutes, Seconds coordinates

[NewDMS](dms/dms.go) accepts decimal latitude and longitude and returns a DMS coordinate or a validation error.

## Installation

`go get -u github.com/KingAkeem/go-dms/dms`

In a separate Go module, save the following example as `test.go`.
```go
package main

import (
    "github.com/KingAkeem/go-dms/dms"
    "fmt"
    "time"
    "log"
)

func main() {
    start := time.Now()
    dmsCoordinate, err := dms.NewDMS(dms.DecimalDegrees{Latitude: 2.21893, Longitude: 1.213905})
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("DMS coordinates: %s\n", dmsCoordinate.String())
    end := time.Now()
    fmt.Printf("Function took %f seconds.\n", end.Sub(start).Seconds())
}
```
**>> go run test.go**

**Output:**
```
    DMS coordinates:
    2°13'8.148000" N 1°12'50.058000" E
    Function took 0.000049 seconds.
```

The location of `go_js_wasm_exec` depends on the Go release. If it is absent from `misc/wasm`, check `lib/wasm` under GOROOT.

**>> GOOS=js GOARCH=wasm go run -exec="$(go env GOROOT)/misc/wasm/go_js_wasm_exec" .** (Compiling as WebAssembly module for Node, run command in the same directory as `test.go`)

Golang WebAssemlby Wiki: https://github.com/golang/go/wiki/WebAssembly

**Output:**
```
    DMS coordinates:
    2°13'8.148000" N, 1°12'50.058000" E
    Function took 0.000478 seconds.
```


### [dms-js](https://github.com/WSDOT-GIS/dms-js)

**index.js:**
```javascript
var dms = require('dms-conversion');
var NanoTimer = require('nanotimer');
var timerObj = new NanoTimer();

var dmsTest = function() {
    var coords = new dms.default(2.21893, 1.213905);
    console.log('DMS Coordinates: ' + coords.toString());
    return coords;
};

var seconds = timerObj.time(dmsTest, "", 's')
console.log('Function took ' + seconds + ' seconds.');
```

**>> node index.js**

**Output:** 
```
    DMS Coordinates: 2°13′8.147999999999422″ N, 1°12′50.058″ E
    Function took 0.001828968 seconds.
```


### [formatcoords](https://github.com/nerik/formatcoords)

**index.js:**
```javascript
var formatcoords = require('formatcoords');
var NanoTimer = require('nanotimer');
var timerObj = new NanoTimer();

var dmsTest = function() {
    var coords = formatcoords(2.21893, 1.213905);
    console.log('DMS Coordinates: ' + coords.format());
    return coords;
};

var seconds = timerObj.time(dmsTest, "", 's')
console.log('Function took ' + seconds + ' seconds.');
```

**>> node index.js**

**Output:** 
```
DMS Coordinates: 2° 13′ 8.14800″ N 1° 12′ 50.05800″ E
Function took 0.002745904 seconds.
```
