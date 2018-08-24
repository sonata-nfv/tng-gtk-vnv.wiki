```shell
$ http sta-vnv-ath-v4-0.5gtango.eu:32002/api/v3/tests/plans
HTTP/1.1 200 OK
Content-Length: 11725
X-Timing: 0.083047675
connection: close
content-type: application/json
x-content-type-options: nosniff

[
    {
        "created_at": "2018-08-09T07:45:32.549+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "8dad911f-6859-4bfc-8545-5cdba26a8eea", 
                "runtime": null, 
                "service_uuid": "a1426ad4-120e-4d50-9547-4a4d58f560c6", 
                "status": "READY"
            }
        ], 
        "package_id": "a72a28d2-070d-4328-8faf-f52ae5793e92", 
        "status": "NS_DEPLOYED", 
        "test_suite_results": [
            {
                "instance_uuid": null, 
                "package_id": "a72a28d2-070d-4328-8faf-f52ae5793e92", 
                "service_uuid": null, 
                "status": null, 
                "test_plan_id": null, 
                "test_uuid": "5339a575-cf2e-4fdd-947f-c29f1838e3b4", 
                "uuid": null
            }
        ], 
        "updated_at": "2018-08-09T07:45:32.549+00:00", 
        "uuid": "5b6bf11c9bf7c60001000001"
    }, 
    {
        "created_at": "2018-08-09T08:19:02.165+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "14b39d0c-f805-4480-ad54-af2802ce362d", 
                "runtime": null, 
                "service_uuid": "a1426ad4-120e-4d50-9547-4a4d58f560c6", 
                "status": "READY"
            }
        ], 
        "package_id": "eeda08b4-879c-4684-a504-96f43cd37858", 
        "status": "SUCCESS", 
        "test_suite_results": [
            {
                "instance_uuid": "14b39d0c-f805-4480-ad54-af2802ce362d", 
                "package_id": "eeda08b4-879c-4684-a504-96f43cd37858", 
                "service_uuid": "a1426ad4-120e-4d50-9547-4a4d58f560c6", 
                "status": "SUCCESS", 
                "test_plan_id": "5b6bf88c9bf7c60001000004", 
                "test_uuid": "8d0e6be3-8f3b-40c2-9717-dc1a6ffbab72", 
                "uuid": "5b6bf8f69bf7c60001000006"
            }
        ], 
        "updated_at": "2018-08-09T08:19:02.165+00:00", 
        "uuid": "5b6bf8f69bf7c60001000007"
    }, 
    {
        "created_at": "2018-08-22T13:47:58.535+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": null, 
                "runtime": null, 
                "service_uuid": "9d1df5a2-835b-4411-b046-4de704e4c7a5", 
                "status": null
            }
        ], 
        "package_id": "d18cf1ad-60d4-4b38-845e-edd7f0d90fde", 
        "status": "CREATED", 
        "test_suite_results": [
            {
                "instance_uuid": null, 
                "package_id": "d18cf1ad-60d4-4b38-845e-edd7f0d90fde", 
                "service_uuid": null, 
                "status": null, 
                "test_plan_id": null, 
                "test_uuid": "e0690939-65ea-44b3-9b44-9b0dcf59812e", 
                "uuid": null
            }
        ], 
        "updated_at": "2018-08-22T13:47:58.535+00:00", 
        "uuid": "5b7d698e9bf7c60001000008"
    }, 
    {
        "created_at": "2018-08-22T14:01:36.731+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "30c02a27-565f-478c-bf42-a19f23c322f5", 
                "runtime": null, 
                "service_uuid": "c912e9d8-41cb-4030-99d0-7833cfe195c4", 
                "status": "READY"
            }
        ], 
        "package_id": "c2f0d288-3060-48ac-8899-38c424d09c77", 
        "status": "SUCCESS", 
        "test_suite_results": [
            {
                "instance_uuid": "30c02a27-565f-478c-bf42-a19f23c322f5", 
                "package_id": "c2f0d288-3060-48ac-8899-38c424d09c77", 
                "service_uuid": "c912e9d8-41cb-4030-99d0-7833cfe195c4", 
                "status": "SUCCESS", 
                "test_plan_id": "5b7d6c559bf7c6000100000a", 
                "test_uuid": "13cdaed3-15a6-415b-aa33-71c367d37c4e", 
                "uuid": "5b7d6cc09bf7c6000100000c"
            }
        ], 
        "updated_at": "2018-08-22T14:01:36.731+00:00", 
        "uuid": "5b7d6cc09bf7c6000100000d"
    }, 
    {
        "created_at": "2018-08-22T15:18:49.943+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "a7ba5df0-da67-4125-b351-d30936424f56", 
                "runtime": null, 
                "service_uuid": "c912e9d8-41cb-4030-99d0-7833cfe195c4", 
                "status": "READY"
            }
        ], 
        "package_id": "33e0b613-1566-4a20-8f59-e47cc3a83707", 
        "status": "FAILED", 
        "test_suite_results": [
            {
                "instance_uuid": "a7ba5df0-da67-4125-b351-d30936424f56", 
                "package_id": "33e0b613-1566-4a20-8f59-e47cc3a83707", 
                "service_uuid": "c912e9d8-41cb-4030-99d0-7833cfe195c4", 
                "status": "FAILED", 
                "test_plan_id": "5b7d7cd29bf7c6000100000f", 
                "test_uuid": "6a29694b-2e16-4287-a7c4-8c001c3faadd", 
                "uuid": "5b7d7ed99bf7c60001000011"
            }
        ], 
        "updated_at": "2018-08-22T15:18:49.943+00:00", 
        "uuid": "5b7d7ed99bf7c60001000012"
    }, 
    {
        "created_at": "2018-08-22T15:41:55.443+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "9d04aea8-7f27-4601-8898-bdec8d3341ee", 
                "runtime": null, 
                "service_uuid": "c912e9d8-41cb-4030-99d0-7833cfe195c4", 
                "status": "READY"
            }
        ], 
        "package_id": "741aec1d-0f5a-4eb3-b47c-39c278993124", 
        "status": "FAILED", 
        "test_suite_results": [
            {
                "instance_uuid": "9d04aea8-7f27-4601-8898-bdec8d3341ee", 
                "package_id": "741aec1d-0f5a-4eb3-b47c-39c278993124", 
                "service_uuid": "c912e9d8-41cb-4030-99d0-7833cfe195c4", 
                "status": "FAILED", 
                "test_plan_id": "5b7d81df9bf7c60001000014", 
                "test_uuid": "60d33c31-1030-4c53-bc53-c774b504f7f7", 
                "uuid": "5b7d84439bf7c60001000016"
            }
        ], 
        "updated_at": "2018-08-22T15:41:55.443+00:00", 
        "uuid": "5b7d84439bf7c60001000017"
    }, 
    {
        "created_at": "2018-08-22T15:59:23.827+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "31757cf5-f668-425a-8aa9-f23a62819a46", 
                "runtime": null, 
                "service_uuid": "c912e9d8-41cb-4030-99d0-7833cfe195c4", 
                "status": "READY"
            }
        ], 
        "package_id": "1e227f35-3c30-4bbe-8965-b1cbfd1d2d4e", 
        "status": "SUCCESS", 
        "test_suite_results": [
            {
                "instance_uuid": "31757cf5-f668-425a-8aa9-f23a62819a46", 
                "package_id": "1e227f35-3c30-4bbe-8965-b1cbfd1d2d4e", 
                "service_uuid": "c912e9d8-41cb-4030-99d0-7833cfe195c4", 
                "status": "SUCCESS", 
                "test_plan_id": "5b7d85f89bf7c60001000019", 
                "test_uuid": "921432b0-a3ef-49bc-91e2-30ebc03b175f", 
                "uuid": "5b7d885b9bf7c6000100001b"
            }
        ], 
        "updated_at": "2018-08-22T15:59:23.827+00:00", 
        "uuid": "5b7d885b9bf7c6000100001c"
    }, 
    {
        "created_at": "2018-08-22T16:19:58.434+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "763bb21e-8485-4ee3-baaa-18e06efe203d", 
                "runtime": null, 
                "service_uuid": "c912e9d8-41cb-4030-99d0-7833cfe195c4", 
                "status": "READY"
            }
        ], 
        "package_id": "77978a82-beb9-4462-a820-6df0be4718af", 
        "status": "NS_DEPLOYED", 
        "test_suite_results": [
            {
                "instance_uuid": null, 
                "package_id": "77978a82-beb9-4462-a820-6df0be4718af", 
                "service_uuid": null, 
                "status": null, 
                "test_plan_id": null, 
                "test_uuid": "0c8a34dd-83d4-46bb-9d57-cc91e6b8c419", 
                "uuid": null
            }
        ], 
        "updated_at": "2018-08-22T16:19:58.434+00:00", 
        "uuid": "5b7d8d2e9bf7c6000100001e"
    }, 
    {
        "created_at": "2018-08-23T08:28:54.683+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "8b7906fb-c2e2-47c6-ae52-d43338190cdd", 
                "runtime": null, 
                "service_uuid": "c912e9d8-41cb-4030-99d0-7833cfe195c4", 
                "status": "READY"
            }
        ], 
        "package_id": "4b74fade-e29d-4691-9761-30e7636f82dd", 
        "status": "NS_DEPLOYED", 
        "test_suite_results": [
            {
                "instance_uuid": null, 
                "package_id": "4b74fade-e29d-4691-9761-30e7636f82dd", 
                "service_uuid": null, 
                "status": null, 
                "test_plan_id": null, 
                "test_uuid": "33c54642-74aa-4f3a-99c8-d457e66b589f", 
                "uuid": null
            }
        ], 
        "updated_at": "2018-08-23T08:28:54.683+00:00", 
        "uuid": "5b7e70469bf7c60001000021"
    }, 
    {
        "created_at": "2018-08-23T10:40:13.693+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "9589b593-6bdf-4645-9a41-2c514b55532d", 
                "runtime": null, 
                "service_uuid": "c912e9d8-41cb-4030-99d0-7833cfe195c4", 
                "status": "READY"
            }
        ], 
        "package_id": "26c38f28-e24c-40c4-8bf8-ac19d024788c", 
        "status": "NS_DEPLOYED", 
        "test_suite_results": [
            {
                "instance_uuid": null, 
                "package_id": "26c38f28-e24c-40c4-8bf8-ac19d024788c", 
                "service_uuid": null, 
                "status": null, 
                "test_plan_id": null, 
                "test_uuid": "f947ec1e-8866-4996-ac56-b159b2fc49d2", 
                "uuid": null
            }
        ], 
        "updated_at": "2018-08-23T10:40:13.693+00:00", 
        "uuid": "5b7e8f0d9bf7c60001000024"
    }, 
    {
        "created_at": "2018-08-24T07:01:20.186+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": null, 
                "runtime": null, 
                "service_uuid": "23745f4a-8595-4289-b156-b5ed711a6b2f", 
                "status": null
            }
        ], 
        "package_id": "44192d0d-17dd-4b61-bcb5-d0c6504b5962", 
        "status": "CREATED", 
        "test_suite_results": [
            {
                "instance_uuid": null, 
                "package_id": "44192d0d-17dd-4b61-bcb5-d0c6504b5962", 
                "service_uuid": null, 
                "status": null, 
                "test_plan_id": null, 
                "test_uuid": "4ba93f18-4ada-44a6-add6-60b5b5f01d1f", 
                "uuid": null
            }
        ], 
        "updated_at": "2018-08-24T07:01:20.186+00:00", 
        "uuid": "5b7fad409bf7c60001000026"
    }, 
    {
        "created_at": "2018-08-24T07:20:01.966+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "6dcc12fb-d762-4f19-a08b-33b240e3093d", 
                "runtime": null, 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "READY"
            }
        ], 
        "package_id": "81042384-524b-449e-8d6f-5aecc91c2789", 
        "status": "FAILED", 
        "test_suite_results": [
            {
                "instance_uuid": "6dcc12fb-d762-4f19-a08b-33b240e3093d", 
                "package_id": "81042384-524b-449e-8d6f-5aecc91c2789", 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "FAILED", 
                "test_plan_id": "5b7fb19c9bf7c60001000028", 
                "test_uuid": "4b29e88f-9271-4872-a9f7-73bb18f31060", 
                "uuid": "5b7fb1a19bf7c6000100002a"
            }
        ], 
        "updated_at": "2018-08-24T07:20:01.966+00:00", 
        "uuid": "5b7fb1a19bf7c6000100002b"
    }, 
    {
        "created_at": "2018-08-24T08:37:02.631+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "b7b2f023-0ed8-4f6f-bc7e-c9eea6fb5a62", 
                "runtime": null, 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "READY"
            }
        ], 
        "package_id": "9b83692c-dee8-4b3d-a9a4-a24f582bd365", 
        "status": "FAILED", 
        "test_suite_results": [
            {
                "instance_uuid": "b7b2f023-0ed8-4f6f-bc7e-c9eea6fb5a62", 
                "package_id": "9b83692c-dee8-4b3d-a9a4-a24f582bd365", 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "FAILED", 
                "test_plan_id": "5b7fc3aa9bf7c6000100002d", 
                "test_uuid": "6dd34883-b2c0-45da-8d5e-c5614affa408", 
                "uuid": "5b7fc3ae9bf7c6000100002f"
            }
        ], 
        "updated_at": "2018-08-24T08:37:02.631+00:00", 
        "uuid": "5b7fc3ae9bf7c60001000030"
    }, 
    {
        "created_at": "2018-08-24T09:54:31.920+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "4d328aa1-8769-44de-8a55-610aef0f9162", 
                "runtime": null, 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "READY"
            }
        ], 
        "package_id": "53493388-28de-4851-9a43-0bf328bdb502", 
        "status": "FAILED", 
        "test_suite_results": [
            {
                "instance_uuid": "4d328aa1-8769-44de-8a55-610aef0f9162", 
                "package_id": "53493388-28de-4851-9a43-0bf328bdb502", 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "FAILED", 
                "test_plan_id": "5b7fd5d09bf7c60001000032", 
                "test_uuid": "4296b0a0-2977-4646-958d-b2b6722f871e", 
                "uuid": "5b7fd5d79bf7c60001000034"
            }
        ], 
        "updated_at": "2018-08-24T09:54:31.920+00:00", 
        "uuid": "5b7fd5d79bf7c60001000035"
    }, 
    {
        "created_at": "2018-08-24T10:39:31.546+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": null, 
                "runtime": null, 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "ERROR"
            }
        ], 
        "package_id": "e3d690d1-0efc-4b00-9d3c-ea74c213f518", 
        "status": "NS_DEPLOY_FAILED", 
        "test_suite_results": [
            {
                "instance_uuid": null, 
                "package_id": "e3d690d1-0efc-4b00-9d3c-ea74c213f518", 
                "service_uuid": null, 
                "status": null, 
                "test_plan_id": null, 
                "test_uuid": "73936087-481d-41e7-aa78-f84df1efc54b", 
                "uuid": null
            }
        ], 
        "updated_at": "2018-08-24T10:39:31.546+00:00", 
        "uuid": "5b7fe0639bf7c60001000037"
    }, 
    {
        "created_at": "2018-08-24T10:46:06.831+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "d233a89d-0171-48d3-bf85-a17be406e228", 
                "runtime": null, 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "READY"
            }
        ], 
        "package_id": "8bdfccdf-5207-4175-b4ed-d90f62fd962e", 
        "status": "SUCCESS", 
        "test_suite_results": [
            {
                "instance_uuid": "d233a89d-0171-48d3-bf85-a17be406e228", 
                "package_id": "8bdfccdf-5207-4175-b4ed-d90f62fd962e", 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "SUCCESS", 
                "test_plan_id": "5b7fe1e59bf7c60001000039", 
                "test_uuid": "86384a5c-3e4a-4b5f-bb30-691717b168da", 
                "uuid": "5b7fe1ee9bf7c6000100003b"
            }
        ], 
        "updated_at": "2018-08-24T10:46:06.831+00:00", 
        "uuid": "5b7fe1ee9bf7c6000100003c"
    }, 
    {
        "created_at": "2018-08-24T11:02:08.142+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "e53e0ce7-d4e5-4f9a-ba2e-c92dfaf6c238", 
                "runtime": null, 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "READY"
            }
        ], 
        "package_id": "658c63ee-f1af-4c77-aa07-c5274ec0cfb6", 
        "status": "SUCCESS", 
        "test_suite_results": [
            {
                "instance_uuid": "e53e0ce7-d4e5-4f9a-ba2e-c92dfaf6c238", 
                "package_id": "658c63ee-f1af-4c77-aa07-c5274ec0cfb6", 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "SUCCESS", 
                "test_plan_id": "5b7fe5a89bf7c6000100003e", 
                "test_uuid": "9c783262-b9ec-47a9-9813-22e047483300", 
                "uuid": "5b7fe5b09bf7c60001000040"
            }
        ], 
        "updated_at": "2018-08-24T11:02:08.142+00:00", 
        "uuid": "5b7fe5b09bf7c60001000041"
    }, 
    {
        "created_at": "2018-08-24T11:12:39.481+00:00", 
        "network_service_instances": [
            {
                "instance_uuid": "bf48b638-dfa6-4e29-b825-4be8315d5266", 
                "runtime": null, 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "READY"
            }
        ], 
        "package_id": "be58ecbc-afcd-4817-841b-ecd40e615abe", 
        "status": "SUCCESS", 
        "test_suite_results": [
            {
                "instance_uuid": "bf48b638-dfa6-4e29-b825-4be8315d5266", 
                "package_id": "be58ecbc-afcd-4817-841b-ecd40e615abe", 
                "service_uuid": "04c7280c-fbff-4371-8549-87d97e3c590d", 
                "status": "SUCCESS", 
                "test_plan_id": "5b7fe81f9bf7c60001000043", 
                "test_uuid": "629868e0-d655-40fe-8395-af1f107cb3db", 
                "uuid": "5b7fe8279bf7c60001000045"
            }
        ], 
        "updated_at": "2018-08-24T11:12:39.481+00:00", 
        "uuid": "5b7fe8279bf7c60001000046"
    }
]
```