POC

**Block user access for sanctioned countries using PingOne risk**

Objective:

Blocking user access for sanctioned countries using PingOne risk.

Background:

User access from sanctioned countries is currently restricted at the PingID level, which is the final step in the authentication process. To enforce this restriction, each application must be manually or via script added to the PingID policy. However, this approach has limitation that applications with names exceeding 20 characters cannot be included in the PingID policy due to naming constraints.

Current Architecture:

<img width="940" height="141" alt="image" src="https://github.com/user-attachments/assets/061341a2-07e7-49c9-a1ba-dd1c3f8b5dd0" />


_Login Flow:_

- Users access the application and get redirected to PingFederate for username & password authentication.
- After the user successfully authenticates with their username and password, device profiling is performed, and the collected data is sent to PingOne Risk for further evaluation.
- Risk evaluation is performed by PingOne Risk, and the resulting risk assessment is forwarded to the Ping Risk Adapter within PingFederate. Based on the assessed risk level, PingID MFA may be triggered.
- If the evaluated risk level is medium or high, the user is redirected to PingID. The PingID policy then verifies the user's country and either approves or denies the access request based on predefined criteria.
- Upon successful completion of multi-factor authentication (MFA) via PingID, the user is granted access to the application.

_Limitations:_

- There is a concern regarding availability of the SSO connections created in PingFederate in the Ping One for Enterprise, meaning PingFederate applications are not available by default to this geo block policy. To remediate that, Ops team is trying to build up a script for non-production to bring the SSO connections to Ping One if it works but it will be an operational overhead to run this script periodically to include newly created applications in the policy and chances of new applications being missed from the policy for few days. We must check with product team for a permanent solution to this
- This policy is available on PingOne for Enterprise where we have already performed user migrations from V1 to V2. So, we need to have a clarity from Product support regarding the EOL for this portal if any and other alternative solution to this in Ping One in future
- This policy will be evaluated only after AD authentication is done and user will be sent to Ping ID for this policy evaluation meaning they will be able to see the authentication page from PingFederate and then will be blocked as applicable
- Ping Risk evaluation is based on multiple factors like anonymous network, ip reputation, user location anomaly, geo location anomaly, impossible travel etc. Person who is changing locations to the sanctioned countries should be flagged by the Ping Risk services for higher risk and will be subjected to this policy

Proposed Solution:

The proposed architecture introduces the PingOne Risk Adapter at the PingFederate level to proactively block user access from sanctioned countries, accompanied by a custom message. This enhancement ensures that access restrictions are enforced before reaching PingID, thereby strengthening compliance and security. Unlike the previous solution, where PingFederate applications are not readily available to pingid policy, the new approach provides comprehensive coverage across all applications. Additionally, it effectively addresses and resolves the limitations present in the current policy framework.

Proposed Architecture:

<img width="940" height="270" alt="image" src="https://github.com/user-attachments/assets/689df8db-2c60-4a63-89a6-1b5ed16897b8" />

_Login flow:_

- Users access the application and get redirected to PingFederate for username & password authentication.
- After the user successfully authenticates with their username and password, device profiling is performed, and the collected data is sent to PingOne Risk for further evaluation.
- Risk evaluation is performed by PingOne Risk, and the resulting risk assessment and country attribute is forwarded to the Ping Risk Adapter within PingFederate. Based on the assessed the country attribute, issuance criteria will determine user access will be granted or not before redirecting it to pingID.
- If the evaluated risk level is medium or high, the user is redirected to PingID. Upon successful completion of multi-factor authentication (MFA) via PingID, the user is granted access to the application.

Configurational Items:

- Ping Risk Adapter

Configuration steps:

- Login to PingFederate
- Navigate Authentication -> IDP Adapters -> PingOne Risk Adapter
- Add "**country**" attribute to PingOne API Response Mappings section, map with value "**/details/country**"

<img width="940" height="214" alt="image" src="https://github.com/user-attachments/assets/c6e67798-7548-45ad-89e6-17870cc6d3f0" />

- Goto issuance criteria, add below expression.

Expression: `#this.get("mapped.country")!=null && #this.get("mapped.country").toString().matches("(?i).\*cuba.\*|.\*syria.\*|.\*north korea.\*|.\*iran.\*")[?@java.lang.Boolean@FALSE:@java.lang.Boolean@TRUE](mailto:?@java.lang.Boolean@FALSE:@java.lang.Boolean@TRUE)`

<img width="939" height="175" alt="image" src="https://github.com/user-attachments/assets/e688d8c6-c9cc-47c5-97fe-80837cc7ac36" />


- Click on save and replicate the cluster.