# Draft of new version of Kasim API (with some breaking changes)

## Overview
Kasim API

### Version information
Version: 1.1.0-SNAPSHOT

### Contact information
Contact Email: admin@executableknowledge.org

### License information
License: LGPL
License URL: http://www.gnu.org/licenses/lgpl-3.0.en.html

### URI scheme
BasePath: /v1
Schemes: HTTP

### Produces

* application/json

## Paths
### Parse code
```
POST /parse
```

#### Description

Parse code and return any errors that may
occur.


#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|QueryParameter|code|Kappa source code|true|string||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|200|Parsed code information|Parse|
|400|errors|No Content|


#### Tags

* Parse

### start running a simulation
```
POST /run
```

#### Description

Given the code and parameters start running a simulation.


#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|BodyParameter|body|Kappa model with parameters|true|Parameter||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|200|An array of tokens|Token array|
|400|Errors|string|


#### Consumes

* application/json

#### Produces

* application/json

#### Tags

* Process

### Results of running simulation
```
GET /process/{token}
```

#### Description

Results of simulation.

#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|PathParameter|token|id of simulation process|true|integer||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|200|state of the running process|SimulationResults|
|400|Errors|No Content|


#### Tags

* Process

### Version of api
```
GET /version
```

#### Description

Returns version information the api.  It also
returns information about the build.


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|200|Version information|Version|


#### Tags

* Version

## Definitions
### FluxData
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|flux_name||false|string||


### FluxMap
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|flux_data||false|FluxData||
|flux_end||false|number||


### Observable
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|time||true|number||
|values||true|number array||


### RunParameters
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|code||true|string||
|nb_plot||false|integer||
|max_time||false|number||
|max_events||false|integer||


### Plot
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|observables||true|Observable array||


### SimulationResults
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|progress||true|Progress||
|plot||true|#Plot||
|unary_distances||false|UnaryDistances array||
|snapshots||false|Snapshot array||
|flux_maps||false|FluxMap array||
|run_parameters||false|RunParameters||

### Progress
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|time_percentage||false|number||
|event||false|integer||
|event_percentage||false|number||
|tracked_events||false|integer||
|is_running||true|boolean||


### Version
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|build||false|string||
|version||true|string||
