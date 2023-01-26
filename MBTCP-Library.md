# Overview
This collection of instructions implement Modbus TCP communication handlers.

# MBTCP_Client
AOI that implements a simple Modbus TCP client.

In contrast to Rockwell's AOI, this instruction:
* supports a variable number of transactions to fit your application's needs.
* does not require additional supporting AOIs

![MBTCP_Client](https://user-images.githubusercontent.com/122491027/214741277-93b5cba4-1f69-430c-b898-f228bcc3396d.PNG)

Shown below are the tags used for instruction setup (ClientTransaction arrays can be of any reasonable size):
![MBTCP_ClientConfig](https://user-images.githubusercontent.com/122491027/214742256-d1fe42dd-d276-43b5-aeff-11049caf3b16.PNG)

# MBTCP_Server (coming soon)
