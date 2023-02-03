VM sends out an ARP request to try and find the MAC address of the gateway.
![20230203_10h24m13s_grim](https://user-images.githubusercontent.com/113876075/216641174-5e53d583-38c5-417e-bf3e-64f5a7731935.png)

Gateway responds with its MAC address.
![20230203_10h24m18s_grim](https://user-images.githubusercontent.com/113876075/216641170-5217fd9d-0d91-4b8a-a595-e6f606bd19ec.png)

The machine first sends out a broadcast to all devices on the network searching for the MAC address of "10.0.2.1", and the router/gateway responds with its MAC address.

ARP broadcast searching for other VM.
![20230203_10h34m55s_grim](https://user-images.githubusercontent.com/113876075/216643633-ab4c3cb9-e631-47c9-b96b-5547cf297f5e.png)

VM found! Replying...
![20230203_10h34m57s_grim](https://user-images.githubusercontent.com/113876075/216643690-1c032204-d4b2-424c-9cbc-89d38ce11a2b.png)
