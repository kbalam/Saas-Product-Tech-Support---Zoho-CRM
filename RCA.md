# RCA — Gmail OAuth Failure (errorCode: 3001)

**Summary:**  
Google returned `access_denied` after permissions were revoked; Zoho CRM attempted token refresh and failed with `errorCode:3001` (emailId mismatch). 

**Evidence:**  
- DevTools: OAuth callback contains `error=access_denied` (screenshot: repro_access_denied.png)  
- UI: CRM shows `{"errorCode":3001 ...}` (screenshot: ui_error_3001.png)

**Root cause:**  
User/owner revoked Zoho’s Google permissions → stored OAuth token invalid → CRM cannot match identity.

**Resolution steps:**  
1. Deactivate old Gmail integration in Zoho CRM.  
2. Reconfigure Gmail via OAuth and allow permissions.  
3. Verify Sync Status = Completed and send test email.  
4. Update ticket with internal note and customer-facing reply.

**Outcome:** Integration restored; ticket marked Resolved.
