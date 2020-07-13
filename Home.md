
# MySQL Connector/C++  

## 1. What  
A library written in C or C++ that communicate with MySQL database server.  
>MySQL database server와 communication을 수행하는 라이브러리.  

Three different APIs are implemented.  
* The new X DevAPI written in C++.    
* The new X DevAPI written in plain C.  
* The Legacy JDBC4-based API.  

Connector/C++ binary distributions include the JDBC connector.
> binary distribution : .so 형태로 배포된다.  
> source distribution : source code형태로 배포되어, 직접 컴파일 후 사용.  

## 2. jdbc api  

#### 2.1. prerequisite  

* Applications that use the JDBC API can use a **server from MySQL 5.6 or higher**.  
* 현재(2020.07.13) MySQL connector 최신 distribution version은 8.0.21.  

## 3. Installation with binary distribution  

* 다운로드 경로  
https://dev.mysql.com/downloads/connector/cpp/  

* 구조
```
$ ~/Desktop/0713/mysql-connector-c++-8.0.21-linux-glibc2.12-x86-64bit : tree
.
├── INFO_BIN
├── INFO_SRC
├── LICENSE
├── README
├── include
│   ├── jdbc
│   │   ├── cppconn
│   │   │   ├── build_config.h
│   │   │   ├── config.h
│   │   │   ├── connection.h
│   │   │   ├── datatype.h
│   │   │   ├── driver.h
│   │   │   ├── exception.h
│   │   │   ├── metadata.h
│   │   │   ├── parameter_metadata.h
│   │   │   ├── prepared_statement.h
│   │   │   ├── resultset.h
│   │   │   ├── resultset_metadata.h
│   │   │   ├── sqlstring.h
│   │   │   ├── statement.h
│   │   │   ├── variant.h
│   │   │   ├── version_info.h
│   │   │   └── warning.h
│   │   ├── mysql_connection.h
│   │   ├── mysql_driver.h
│   │   └── mysql_error.h
│   ├── mysql
│   │   └── jdbc.h
│   └── mysqlx
│       ├── common
│       │   ├── api.h
│       │   ├── error.h
│       │   ├── op_if.h
│       │   ├── settings.h
│       │   ├── util.h
│       │   └── value.h
│       ├── common.h
│       ├── common_constants.h
│       ├── devapi
│       │   ├── collations.h
│       │   ├── collection_crud.h
│       │   ├── common.h
│       │   ├── crud.h
│       │   ├── detail
│       │   │   ├── crud.h
│       │   │   ├── error.h
│       │   │   ├── result.h
│       │   │   ├── row.h
│       │   │   ├── session.h
│       │   │   └── settings.h
│       │   ├── document.h
│       │   ├── error.h
│       │   ├── executable.h
│       │   ├── mysql_charsets.h
│       │   ├── mysql_collations.h
│       │   ├── result.h
│       │   ├── row.h
│       │   ├── settings.h
│       │   └── table_crud.h
│       ├── xapi.h
│       └── xdevapi.h
└── lib64
    ├── libcrypto.so -> libcrypto.so.1.1
    ├── libcrypto.so.1.1
    ├── libmysqlcppconn-static.a
    ├── libmysqlcppconn.so -> libmysqlcppconn.so.7
    ├── libmysqlcppconn.so.7 -> libmysqlcppconn.so.7.8.0.21
    ├── libmysqlcppconn.so.7.8.0.21
    ├── libmysqlcppconn8-static.a
    ├── libmysqlcppconn8.so -> libmysqlcppconn8.so.2
    ├── libmysqlcppconn8.so.2 -> libmysqlcppconn8.so.2.8.0.21
    ├── libmysqlcppconn8.so.2.8.0.21
    ├── libssl.so -> libssl.so.1.1
    └── libssl.so.1.1

```

<br/>

## 4. Build a application using this library.  

To avoid issues, ensure that these factors are the same for your applications and Connector/C++ itself:
>불필요한 이슈를 없애고자한다면, 당신의 application을 빌드할 때, mysql library를 컴파일했던 컴파일러의 버전까지 맞추어라.

* /INFO_BIN  
```
MySQL Connector/C++ Build Information

build-date           :  2020-06-18
os-info              :  Linux-3.8.13-68.3.4.el6uek.x86_64
compiler             :  GNU 7.3.1
protobuf-version     :  3.6.1
build-type           :  Release
ssl-library          :  OpenSSL 1.1.1g
mysql-version        :  8.0.21
```

To compile Connector/C++ applications that use the legacy JDBC API.  
>legacy JDBC API를 사용하는 application을 빌드할 때는 Boost header files가 필요하다.  

* mysql connector 라이브러리가 boost library에 의존하고 있다.  
```
include/jdbc/mysql_connection.h

#include "cppconn/connection.h"
#include <boost/shared_ptr.hpp>
#include <boost/scoped_ptr.hpp>
...
```


```
./main: error while loading shared libraries: libmysqlcppconn.so.7: cannot open shared object file: No such file or directory
```

* 논문  


https://patents.google.com/patent/US7631083B2/en








  


