This
```shell
$ http pre-int-vnv-bcn.5gtango.eu:32002/api/v3/tests/descriptors
HTTP/1.1 200 OK
Content-Length: 2213
X-Timing: 0.051649659
connection: close
content-type: application/json
x-content-type-options: nosniff

[
    {
        "created_at": "2018-08-24T08:26:19.646+00:00", 
        "md5": "ced22360c28972a908c709efa72f63e2", 
        "signature": null, 
        "status": "active", 
        "testd": {
            "author": "Felipe Vicens, ATOS", 
            "description": "\"Test descriptor for http benchmarking\"\n", 
            "descriptor_schema": "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/test-descriptor/testdescriptor-schema.yml", 
            "name": "http-benchmark-test", 
            "test_category": [
                {
                    "category_type": "performance"
                }
            ], 
            "test_configuration_parameters": [
                {
                    "content_type": "text/plain", 
                    "parameter_definition": "location of the test file", 
                    "parameter_name": "config_file", 
                    "parameter_value": "config.cfg"
                }, 
                {
                    "content_type": "text/plain", 
                    "parameter_definition": "bash script to run the http benchmark test within docker container", 
                    "parameter_name": "runner_file", 
                    "parameter_value": "runner.sh"
                }
            ], 
            "test_execution": [
                {
                    "tag_id": "tag_001", 
                    "test_tag": "http"
                }, 
                {
                    "tag_id": "atos:haproxy:0.1", 
                    "test_tag": "ns_under_test"
                }
            ], 
            "test_type": "bash", 
            "vendor": "eu.5gtango.atos.simple-test-descriptor", 
            "version": "0.1"
        }, 
        "updated_at": "2018-08-24T08:26:19.646+00:00", 
        "username": null, 
        "uuid": "0cdc97d0-6b99-4089-8ae2-8c7c670e6f89"
    }, 
    {
        "created_at": "2018-08-24T08:30:32.042+00:00", 
        "md5": "319cf6e84c50bf728f34a9f88c2c394d", 
        "signature": null, 
        "status": "active", 
        "testd": {
            "author": "Felipe Vicens, ATOS", 
            "description": "\"Test descriptor for http benchmarking\"\n", 
            "descriptor_schema": "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/test-descriptor/testdescriptor-schema.yml", 
            "name": "http-benchmark-test-advanced", 
            "test_category": [
                {
                    "category_type": "performance"
                }
            ], 
            "test_configuration_parameters": [
                {
                    "content_type": "text/plain", 
                    "parameter_definition": "location of the test file", 
                    "parameter_name": "config_file", 
                    "parameter_value": "config.cfg"
                }, 
                {
                    "content_type": "text/plain", 
                    "parameter_definition": "bash script to run the http benchmark test within docker container", 
                    "parameter_name": "runner_file", 
                    "parameter_value": "runner.sh"
                }
            ], 
            "test_execution": [
                {
                    "tag_id": "tag_001", 
                    "test_tag": "http-advanced"
                }, 
                {
                    "tag_id": "atos:haproxy:0.1", 
                    "test_tag": "ns_under_test"
                }
            ], 
            "test_type": "bash", 
            "vendor": "eu.5gtango.atos.simple-test-descriptor", 
            "version": "0.1"
        }, 
        "updated_at": "2018-08-24T08:30:32.042+00:00", 
        "username": null, 
        "uuid": "83020a54-54d1-4931-b6e0-a52918ef0c9f"
    }
]
```


```shell
$ http pre-int-vnv-bcn.5gtango.eu:32002/api/v3/tests/descriptors/83020a54-54d1-4931-b6e0-a52918ef0c9f
HTTP/1.1 200 OK
Content-Length: 1114
X-Timing: 0.04829684
connection: close
content-type: application/json
x-content-type-options: nosniff

{
    "created_at": "2018-08-24T08:30:32.042+00:00", 
    "md5": "319cf6e84c50bf728f34a9f88c2c394d", 
    "signature": null, 
    "status": "active", 
    "testd": {
        "author": "Felipe Vicens, ATOS", 
        "description": "\"Test descriptor for http benchmarking\"\n", 
        "descriptor_schema": "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/test-descriptor/testdescriptor-schema.yml", 
        "name": "http-benchmark-test-advanced", 
        "test_category": [
            {
                "category_type": "performance"
            }
        ], 
        "test_configuration_parameters": [
            {
                "content_type": "text/plain", 
                "parameter_definition": "location of the test file", 
                "parameter_name": "config_file", 
                "parameter_value": "config.cfg"
            }, 
            {
                "content_type": "text/plain", 
                "parameter_definition": "bash script to run the http benchmark test within docker container", 
                "parameter_name": "runner_file", 
                "parameter_value": "runner.sh"
            }
        ], 
        "test_execution": [
            {
                "tag_id": "tag_001", 
                "test_tag": "http-advanced"
            }, 
            {
                "tag_id": "atos:haproxy:0.1", 
                "test_tag": "ns_under_test"
            }
        ], 
        "test_type": "bash", 
        "vendor": "eu.5gtango.atos.simple-test-descriptor", 
        "version": "0.1"
    }, 
    "updated_at": "2018-08-24T08:30:32.042+00:00", 
    "username": null, 
    "uuid": "83020a54-54d1-4931-b6e0-a52918ef0c9f"
}
```

```
curl -X POST pre-int-vnv-bcn.5gtango.eu:32002/api/v3/tests/descriptors/83020a54-54d1-4931-b6e0-a52918ef0c9f/executions
``