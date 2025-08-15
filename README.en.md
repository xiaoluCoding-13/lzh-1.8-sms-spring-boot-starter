

# lzh-1.8-sms-spring-boot-starter

## Introduction
`lzh-1.8-sms-spring-boot-starter` is a Spring Boot Starter designed to integrate Alibaba Cloud SMS (Aliyun SMS) into your project, enabling quick and convenient SMS sending. This project utilizes the SDK provided by Alibaba Cloud and encapsulates common SMS sending functionalities.

## Features
- Supports enabling or disabling Alibaba Cloud SMS service through configuration.
- Allows customization of SMS signatures, template codes, and recipient phone numbers.
- Provides a clean API interface for sending SMS.
- Uses `Gson` for JSON data processing, facilitating data conversion.

## Main Components
- `AliyunSMSComponentConfig`: Spring Boot auto-configuration class used to create the `SmsComponent` Bean.
- `AliYunSMSProperty`: Used to load properties related to Alibaba Cloud SMS service from the configuration file.
- `SmsComponent`: Core SMS sending component that encapsulates the specific implementation of sending SMS.

## Configuration Instructions
Before using this Starter, add the following configuration to your Spring Boot configuration file (application.yml or application.properties):

```yaml
aliyun:
  sms:
    enabled: true # Enable SMS service
    regionId: your-region-id
    accessKeyId: your-access-key-id
    secret: your-secret
    endPoint: your-endpoint
    product: your-product
    domainUrl: your-domain-url
    connectionTimeout: 5000
    readTimeout: 5000
```

## Usage Example
By injecting an instance of `SmsComponent`, you can directly use its methods to send SMS:

```java
@Autowired
private SmsComponent smsComponent;

public void sendSMS(String phone, String smsSignature, String templateCode, Map<String, String> params) {
    smsComponent.doSendSms(phone, smsSignature, templateCode, params);
}
```

## Exception Handling
- `VinusException`: Custom runtime exception used to handle errors that occur during SMS sending.

## Enum Classes
- `AliyunSmsApiErrorCode`: Defines error codes for the Alibaba Cloud SMS service API.

## Contribution Guide
Contributions or suggestions to this project are welcome. Simply Fork the project and submit a Pull Request after making your modifications.

## Open Source License
This project is licensed under the MIT License. For more details, please refer to the LICENSE file included in the project.