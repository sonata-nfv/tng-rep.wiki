This page details the **Network Service Records** API.

Records are created or updated as a consequence of service instantiation, which creates or updates one record per each service and function instance.

# `/records/nsr/ns-instances`
## GET
Through this endpoint GET request, the Records returns a `JSON` formatted paginated list of service records.

* Request:
```
curl -X GET -H "Content-type:application/json" <base URL>/records/nsr/ns-instances
```
* Response:
```
[
    {
        "created_at": "2018-02-26T16:27:55.863+00:00",
        "descriptor_version": "u1XvQWLbFaQQn.X8rBMr9pRwJSAZy5WhBFy8_OUt9-SzGOAR.490Oc4Ns.XtUN_8QhIJ6VXKbXza.TdAy08kC4",
        "status": "normal operation",
        "updated_at": "2018-02-26T16:27:55.863+00:00",
        "uuid": "32adeb1e-d981-16ec-dc44-e288e80067a1",
        "version": "1"
    }
]
```
## POST
Through this endpoint POST request, the Records store a `JSON` of service record.
* Request:
```
curl -X POST -H "Content-type:application/json" --data-binary @spec/fixtures/nsr-example.json <base URL>/records/nsr/ns-instances
```
* Response:
```
{
   "created_at":"2018-02-26T16:27:55.863+00:00",
   "descriptor_version":"u1XvQWLbFaQQn.X8rBMr9pRwJSAZy5WhBFy8_OUt9-SzGOAR.490Oc4Ns.XtUN_8QhIJ6VXKbXza.TdAy08kC4",
   "status":"normal operation",
   "updated_at":"2018-02-26T16:27:55.863+00:00",
   "version":"1",
   "uuid":"32adeb1e-d981-16ec-dc44-e288e80067a1"
}
```
# `/records/nsr/ns-instances:<service_instance_uuid>`
## GET
Through this endpoint GET request, the Records returns a `JSON` of service record requested.
* Request:
```
curl -X GET -H "Content-type:application/json" <base URL>/records/nsr/ns-instances/<service_instance_uuid>
```
* Response:
```
[
    {
        "created_at": "2018-02-26T16:27:55.863+00:00",
        "descriptor_version": "u1XvQWLbFaQQn.X8rBMr9pRwJSAZy5WhBFy8_OUt9-SzGOAR.490Oc4Ns.XtUN_8QhIJ6VXKbXza.TdAy08kC4",
        "status": "normal operation",
        "updated_at": "2018-02-26T16:27:55.863+00:00",
        "uuid": "32adeb1e-d981-16ec-dc44-e288e80067a1",
        "version": "1"
    }
]
```

## PUT (TODO)
Through this endpoint GET request, the Records returns a `JSON` of service record requested.
* Request:
```
curl -X GET -H "Content-type:application/json" <base URL>/records/nsr/ns-instances/<service_instance_uuid>
```
* Response:
```
[
    {
        "created_at": "2018-02-26T16:27:55.863+00:00",
        "descriptor_version": "u1XvQWLbFaQQn.X8rBMr9pRwJSAZy5WhBFy8_OUt9-SzGOAR.490Oc4Ns.XtUN_8QhIJ6VXKbXza.TdAy08kC4",
        "status": "normal operation",
        "updated_at": "2018-02-26T16:27:55.863+00:00",
        "uuid": "32adeb1e-d981-16ec-dc44-e288e80067a1",
        "version": "1"
    }
]
```






