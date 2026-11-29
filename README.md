# AZ-104-Bicep-NSG-Rule-Test.
Steps: 1) Deployed deny-http-test for inbound TCP 80.
2) Verified "Deny" in Network Watcher.
3) Added allow-http-test-source for 10.10.1.10 to 10.10.1.4 on port 80.
4) Verified "Allow" in Network Watcher. Evidence: include main.bicep, a screenshot showing "Deny" with deny-http-test, and a screenshot showing "Allow" with allow-http-test-source.
