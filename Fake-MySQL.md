## Fake MySQL

> efore using this module, you need to enable the corresponding port in the control panel.

<img width="1004" alt="image" src="https://github.com/user-attachments/assets/ad89e788-40ae-4ce7-b466-efe28edcc93a" />


### FakeMySQLPayload

The FakeMySQL module is similar to the JNDI module. This module enables MySQL JDBC deserialization. JNDI passes the token through the LDAP parameters, while FakeMySQL passes the token through the MySQL username. It also has the same fault tolerance mechanism as the JNDI module.

FakeMySQL primarily focuses on Java deserialization techniques.

![image](https://github.com/user-attachments/assets/aa94d16d-e675-4180-8841-91398e6339b4)

### FakeMysqlShowHandPayload

Using the FakeMysqlShowHandPayload chain, dozens of common Java deserialized payloads can be generated in batches

The process for using FakeMysqlShowHandPayload is identical to the JndiShowHandPayload in the JNDI module. It can be integrated into Burp Suite for batch requests.

![image](https://github.com/user-attachments/assets/34bff5ad-85eb-40d3-86c3-310374423011)

The DNSLog results in the FakeMySQL module may appear similar to those in the JNDI module but might have some subtle differences.

![image](https://github.com/user-attachments/assets/7b9f573e-848c-404b-9172-aae420eca82f)


**javanativepayload.k4.transformerwithjs.jsconvert.macos.xxxxx.eyes.sh**

The exploitation methods corresponding to the DNSLog results are as follows (the bytecode list can be selected arbitrarily):

![image](https://github.com/user-attachments/assets/48bbfa21-39aa-4338-a2ea-9518c1c52542)


