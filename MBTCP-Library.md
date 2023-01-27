
![LLMBTCP](https://user-images.githubusercontent.com/122491027/215129149-2cf06455-3a9f-4335-a5ac-29a3ad19fd80.PNG)

# Overview
This collection of instructions implement Modbus TCP communication handlers.

# MBTCP_Client
AOI that implements a simple Modbus TCP client (sample program provided in the same source directory).

In contrast to Rockwell's AOI, this instruction:
* supports a variable number of transactions to fit your application's needs.
* does not require additional supporting AOIs

![MBTCP_Client](https://user-images.githubusercontent.com/122491027/214741277-93b5cba4-1f69-430c-b898-f228bcc3396d.PNG)

Shown below are the tags used for instruction setup:

![MBTCP_ClientConfig](https://user-images.githubusercontent.com/122491027/214742765-61a34cda-04f8-4e74-9431-51029f146421.PNG)

Shown below are various Message configurations:

![MBTCP_ClientMsgCreate](https://user-images.githubusercontent.com/122491027/214744394-67ebd7db-deae-467b-965b-f6b946a3090d.PNG)
![MBTCP_ClientMsgConnect](https://user-images.githubusercontent.com/122491027/214744576-587a5ddd-1dd2-47fa-8e47-aa0c38ecb6ac.PNG)
![MBTCP_ClientMsgRead](https://user-images.githubusercontent.com/122491027/214744617-86253afa-2618-49c4-9559-973e13d6c2fe.PNG)
![MBTCP_ClientMsgWrite](https://user-images.githubusercontent.com/122491027/214744704-f4894922-0491-4b75-a887-56c4ebaba3c2.PNG)
![MBTCP_ClientMsgDelete](https://user-images.githubusercontent.com/122491027/214744725-3742cec4-efed-4209-bd51-4b2c02df4282.PNG)
![MBTCP_ClientMsgSetAttrSingle](https://user-images.githubusercontent.com/122491027/214744736-5e37151a-391f-4fe9-a973-96932fb665f2.PNG)

# MBTCP_Server (coming soon)
