## Introduction

The ITU-R [M.2101](https://www.itu.int/dms_pubrec/itu-r/rec/m/R-REC-M.2101-0-201702-I!!PDF-E.pdf) specifies that the ACIR (Adjacent Channel Interference Ratio) should be calculated based on per UE allocated RB (Resource Blocks).​

​
Adjacent Channel Leakage Ratio (ACLR) and Adjacent Channel Selectivity (ACS) are critical performance metrics. However, both ACLR and ACS values are typically specified as single figures in standards, with no clear method for compensation.


While techniques such as Frequency Dependent Rejection (FDR) have been proposed, their effectiveness is limited without a well-defined receiving mask.
​

"Transmit spectrum masks are readily available via standardization​ documents, but these requirements do not generally extend to receivers.​
There is often reluctance by system operators to provide the receiver​ filter as it can reveal sensitive information about their network." (Interference Analysis Modelling Radio Systems for Spectrum Management, John Pahl Wiley - 2016).

The following model is used to compute the total interference power into the IMT UEs.

<img width="994" alt="image" src="https://github.com/user-attachments/assets/1209c226-57ef-447d-88db-5325c2b1eb1a" />

## Interference into the UE

When analyzing UE (User Equipment) as a victim in adjacent channel scenarios, or even in certain co-channel scenarios, it is crucial to account for variations in received interference power among different UEs.

Following are examples depicting how the interference is computed in the simulator where the IMT-DL (UE) is the interfered-with system.

### No band overlap between the IMT-DL and System bands.

<img width="580" alt="image" src="https://github.com/user-attachments/assets/d9720b74-2a4c-482d-8a9a-7552c412af73" />

Here the interferer emission-mask is used to calculate the amount of power into the UEs 1, 2, and 3.

### Partial channel overlap
<img width="576" alt="image" src="https://github.com/user-attachments/assets/df583c34-b309-4556-b8ca-709cf924c44e" />

When there is partial channel overlap, the amount of interference power for each UE in the overlap region is calculated as a weight factor between the overlapped band and the UE RBs band. 
In the following example, UE1 receives part of the in-band power from the interferer system. Whereas UEs 1 and 2 receives interference from the OOB emissions.
<img width="590" alt="image" src="https://github.com/user-attachments/assets/da87d0b7-4e81-4310-a769-3ff30a5f3d52" />

### Co-channel interference: System Bandwidth < IMT Bandwidth

This example is similar to the partial channel overlap. The amount of interference power for each UE in the overlap region is calculated as a weight factor between the overlapped band and the UE RBs band. UE1 weight factor is equal to 1, and UE2 weight factor is 0.5. UE3 is in the OOB emission domain.

<img width="573" alt="image" src="https://github.com/user-attachments/assets/b81c7cb0-86b0-49b7-910e-c35d2beb0d95" />
