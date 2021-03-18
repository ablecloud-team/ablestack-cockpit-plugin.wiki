# [ABLESTACK API Document](ABLESTACK-API-Document)
###### _ABLECLOUD ABLESTACK Allo v0.1 API Reference_
## actionSample
클러스터 구성

### Request Parameters
|[Request Parameters]|[Description]|[Required]|
|:---:|:---:|:---:|
|    cluster name       |     생성할 클러스터의 이름                                    |   True    |
|    host names       |     클러스터를 구성할 호스트(hostname) 목록                    |   True    |

### Response Tags
|[Response Name]|[Description]|
|:---:|:---:|
|    code       |                200                         | 
|    cluster name       |               클러스터 이름                         | 
|    hosts       |               클러스터를 구성하는 호스트 목록                        | 

### Sample Code
```
python3 main.py config --cluster cloudcenter_cluster --hosts ablecube1 ablecube2 ablecube3
```


리소스 생성

### Request Parameters
|[Request Parameters]|[Description]|[Required]|
|:---:|:---:|:---:|
|    resource name       |     생성할 리소스의 이름                                    |   True    |
|    xml path       |     Virtual Domain(cloudcenter VM)의 xml 파일 절대 경로         |   True    |

### Response Tags
|[Response Name]|[Description]|
|:---:|:---:|
|    code       |                200                         | 
|    resource name       |               리소스 이름                         | 
|    hypervisor       |               qemu:///system                        | 
|    config       |               xml 파일의 절대 경로                        | 
|    migration_transport       |               ssh                        | 

### Sample Code
```
python3 main.py create --resource cloudcenter_res --xml /opt/cloudcenter.xml
```


리소스 시작

### Request Parameters
|[Request Parameters]|[Description]|[Required]|
|:---:|:---:|:---:|
|    resource name       |     리소스의 이름                                    |   True    |

### Response Tags
|[Response Name]|[Description]|
|:---:|:---:|
|    code       |                200                         | 
|    val       |               enable                        | 

### Sample Code
```
python3 main.py enable --resource cloudcenter_res
```


리소스 정지

### Request Parameters
|[Request Parameters]|[Description]|[Required]|
|:---:|:---:|:---:|
|    resource name       |     리소스의 이름                                    |   True    |

### Response Tags
|[Response Name]|[Description]|
|:---:|:---:|
|    code       |                200                         | 
|    val       |              disable                        | 

### Sample Code
```
python3 main.py disable --resource cloudcenter_res
```


리소스 이동

### Request Parameters
|[Request Parameters]|[Description]|[Required]|
|:---:|:---:|:---:|
|    resource name       |     리소스의 이름                                    |   True    |
|    target host       |     마이그레이션 할 대상 호스트(hostname)                                    |   True    |

### Response Tags
|[Response Name]|[Description]|
|:---:|:---:|
|    code       |                200                         | 
|    current host       |               현재 리소스가 실행중인 호스트                       | 
|    target host       |               마이그레이션 할 대상 호스트                       | 

|[Response Name]|[Description]|
|:---:|:---:|
|    code       |                500                         | 
|   val       |       cannot be migrated to the same host.                              | 

|[Response Name]|[Description]|
|:---:|:---:|
|    code       |                501                         | 
|    val       |              Migration is not possible while stopped.                      | 

### Sample Code
```
python3 main.py move --resource cloudcenter_res --target ablecube3
```


리소스 클린업

### Request Parameters
|[Request Parameters]|[Description]|[Required]|
|:---:|:---:|:---:|
|    resource name       |     리소스의 이름                                    |   True    |

### Response Tags
|[Response Name]|[Description]|
|:---:|:---:|
|    code       |                200                         | 
|    val       |              cleanup                        | 

### Sample Code
```
python3 main.py cleanup --resource cloudcenter_res
```


리소스 삭제

### Request Parameters
|[Request Parameters]|[Description]|[Required]|
|:---:|:---:|:---:|
|    resource name       |     리소스의 이름                                    |   True    |

### Response Tags
|[Response Name]|[Description]|
|:---:|:---:|
|    code       |                200                         | 
|    val       |              remove                        | 

### Sample Code
```
python3 main.py remove --resource cloudcenter_res
```


리소스 상태 조회

### Request Parameters
|[Request Parameters]|[Description]|[Required]|
|:---:|:---:|:---:|
|    resource name       |     리소스의 이름                                    |   True    |

### Response Tags
|[Response Name]|[Description]|
|:---:|:---:|
|    code       |                200                         | 
|    clustered host       |              리소스의 클러스터에 구성되어 있는 호스트 목록                        | 
|    started      |              리소스가 실행중인 호스트(hostname)   (실행중이지 않을 때에는 null)                     | 
|    active       |              리소스 실행 상태 (true or false)                        | 
|    blocked       |            리소스 잠김 상태 (true or false)                        | 
|    failed       |              리소스 실행 실패 여부 (true or false)                        | 

### Sample Code
```
python3 main.py status --resource cloudcenter_res
```