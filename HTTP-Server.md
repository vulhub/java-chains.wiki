> Before using this module, you need to enable the corresponding port in the control panel.

# Fastjson Groovy RCE
Using an HTTP Server and opening the corresponding HTTP port, select OtherPayload.

In the cascading selector, check GroovyJarConvert. This Gadget will process the bytecode into the Groovy Jar Payload format, which is a Jar package. Then, it will be hosted on an HTTP Server on an HTTP port. After clicking "Generate", an HTTP link will be generated, which can then be used in the Fastjson Groovy payload.

![image](https://github.com/user-attachments/assets/4f5be336-5061-4ae3-8032-4834a62e0902)

reference: https://github.com/Lonely-night/fastjsonVul


# PostgreSQL JDBC Attack

PostgreSQL (CVE-2022-21724) in conjunction with SpringBean allows for remote loading of XML files, bytecode execution, and output echoing.

![image](https://github.com/user-attachments/assets/f872ef3e-743e-42cb-84a3-a367ae636b86)


![image](https://github.com/user-attachments/assets/0f5a0d4a-a8d2-4bf9-954d-9024f9d29a38)


