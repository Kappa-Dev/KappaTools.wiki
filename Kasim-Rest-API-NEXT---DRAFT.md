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
GET /parse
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
POST /process
```

#### Description

Given the code and parameters start running a simmulation.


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

### Status of running simulation
```
GET /process/{token}
```

#### Description

Status of simulation.


#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|PathParameter|token|id of simulation process|true|integer||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|200|state of the running process|Status|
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
|time||false|number||
|values||false|number array||


### Parameter
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|code||false|string||
|nb_plot||false|integer||
|max_time||false|number||
|max_events||false|integer||


### Plot
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|observables||false|Observable array||


### Status
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|plot||false|#Plot||
|time_percentage||false|number||
|event||false|integer||
|event_percentage||false|integer||
|tracked_events||false|integer||
|unary_distances||false|UnaryDistances array||
|snapshots||false|Snapshot array||
|flux_maps||false|FluxMap array||
|is_running||false|boolean||
|code||false|string||
|nb_plot||false|integer||
|max_time||false|number||
|max_events||false|integer||


### Version
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|build||false|string||
|version||false|string||
