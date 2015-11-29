#MAPI Inspector for Fiddler User Guide

The Messaging Application Programming Interface (MAPI) Inspector for [Fiddler](http://www.telerik.com/fiddler) allows a Fiddler-user to view Outlook client requests and Exchange server responses that use the MAPI over HTTP protocol, which is specified in [MS-OXCMAPIHTTP](https://msdn.microsoft.com/en-us/library/dn530952(v=exchg.80).aspx). The MAPI Inspector for Fiddler is an extension to Fiddler.

**Table of Contents:**

- Configuring Fiddler to Capture Outlook/Exchange Traffic
- Viewing Outlook/Exchange Traffic
- Viewing Request and Response

##Configuring Fiddler to Capture Outlook/Exchange Traffic

If Outlook/Exchange traffic is encrypted, you must configure Fiddler to decrypt HTTPS traffic; otherwise, Fiddler is not able to display the request and response data in the MAPI Inspector. You may also want to configure Fiddler to filter out traffic that is not Outlook/Exchange.

###Enabling Decryption

To enable HTTPS traffic decryption in Fiddler, go to *Tools > Fiddler Options*. On the *HTTPS* tab of the *Fiddler Options* dialog box, check the box labeled *Capture HTTPS CONNECTs*; next, check the box labeled *Decrypt HTTPS traffic*. To focus on Outlook/Exchange traffic and to save CPU cycles and memory, you may want to exclude certain traffic, such as the traffic of a browser, from being decrypted. The dropdown box that is just below the *Decrypt HTTPS traffic* label allows you to select which processes will have traffic decrypted.

After enabling HTTPS traffic decryption, Fiddler generates a self-signed root certificate and prompts you to trust this certificate. To complete the configuration of Fiddler for traffic decryption, you must trust the Fiddler root certificate when prompted to do so.
