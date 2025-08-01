# Telecom_Testing_Project
Manual QA testing project focused on DWDM-based telecom systems. Covers Link Monitoring, Channel Addition, BER Testing, and Failover scenarios using detailed test plans and test cases.

# Optical Network QA Validation Project

## 📌 Project Overview
This project aims to perform **manual QA testing** on core telecom network functionalities in a **DWDM-based optical network** system. The focus is on validating reliability, stability, and correctness of the following modules:

- 🔗 Link Monitoring  
- ➕ Channel Addition  
- 🧪 BER (Bit Error Rate) Testing  
- 🔁 Failover Mechanisms

## 🎯 Objective
- Ensure that optical links are monitored accurately with correct alarm generation.
- Verify the dynamic addition of channels does not impact network performance.
- Measure BER to ensure data integrity under load.
- Validate system response during link or node failures (failover testing).

## 🧪 Testing Type
- Manual Testing (No automation tools used)

## 🧰 Environment
- **Testing Interface:** NMS GUI and/or CLI  
- **OS Used:** Windows/Linux  
- **Tools:** Excel (Test case management), CLI (log analysis), Wireshark (optional for packet inspection)  
- **Network Simulation:** DWDM simulation (hypothetical/mock setup)

## 📋 Test Artifacts
- ✅ **Test Plan**  
- ✅ **Detailed Test Cases**  
- ✅ **Defect Report** 
- ✅ **Test Summary Report**  


All artifacts are included in this repository in `.xlsx` format under the `/TestDocs` folder.

## 🔍 Modules and Sample Test Cases

### 1. Link Monitoring
- Validate alarm generation when optical link goes down.
- Check for real-time updates in NMS dashboard.

### 2. Channel Addition
- Verify successful provisioning of new channels.
- Check for configuration conflicts or service degradation.

### 3. BER Testing
- Perform testing under idle and stressed conditions.
- Validate acceptable BER limits.

### 4. Failover Testing
- Disconnect primary link and observe traffic redirection.
- Confirm failover alarms and service restoration.

## 📈 Results
- All test cases executed and documented.
- Critical/High bugs addressed and logged.
- Final test summary and recommendation provided.

## 👩‍💻 Tested By
Palak Soni


## 📎 How to Use This Project
1. Open the `TestDocs/` folder.
2. Start with `Test_Plan.xlsx`.
3. Review test cases and scenarios.
4. Use as a base project or reference for QA interviews.



