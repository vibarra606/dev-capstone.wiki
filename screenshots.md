## Network Isolation Verification (#91)

Confirmed attack-box and business-box can communicate with each
other on isolated_lab_net, and neither can reach the real internet.

**Internal connectivity (business-box -> attack-box):

**External isolation (business-box -> 8.8.8.8):

**External isolation (attack-box -> 8.8.8.8):

Network config: isolated_lab_net, driver: bridge, internal: true
(docker-compose.yml)
<img width="1536" height="976" alt="us3 6_sc" src="https://github.com/user-attachments/assets/5956043b-0505-4170-8c31-319eb3a93cda" />

This is a screenshot where we created test containers to ping to an isolated network and ensure that the network is isolated. This shows the ping failing meaning the network was isolated successfully:
<img width="1536" height="976" alt="us4 2_sc" src="https://github.com/user-attachments/assets/1b8a5e4b-abb3-4677-83ab-6af7dbacf190" />

This is the employee virtual machine setup and configurations:
<img width="1620" height="1000" alt="Screenshot 2026-09-30 135032" src="https://github.com/user-attachments/assets/2e55ad4b-efc9-4035-885c-4e3eb7bddf9d" />

This a screenshot of proof that docker was installed and was running properly:
<img width="1536" height="976" alt="us3 1_sc" src="https://github.com/user-attachments/assets/cfdbb9cd-4d73-40fd-8a71-e73d6745e38c" />
