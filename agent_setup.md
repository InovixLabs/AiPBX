# AiPBX Agent and SIP Trunk Setup

This guide configures the tested outbound registration profile on AiPBX 1.82.9 and connects a browser agent to it. Keep the carrier SIP account in the trunk. Each agent signs in to AiPBX with their own portal account and extension.

## SIP profile

| Setting | Value |
| --- | --- |
| SIP registrar | `103.174.152.115:5060` |
| Remote Server IP Address | `103.174.152.115` |
| SIP Port and transport | `5060` over UDP |
| SIP Username (Auth Username) | `1004` |
| SIP password | Current carrier-issued secret from the credential store |
| Connection Mode | Outbound registration (we register to provider) |
| SIP Outbound Proxy | Blank |
| From User | `1004` |
| From Domain | Blank for this IP-based registrar address |
| REGISTER Contact user | `1004` |
| STUN | Off for this direct SIP profile. Browser ICE and TURN are separate. |

Use this registrar and account only for deployments authorized by the carrier. Enter the password in the portal. Keep it out of this file, Git, screenshots and shared traces.

## Configure the trunk in the portal

Before saving a new trunk for this profile, check **Pending Changes** and turn off **Apply changes at once** if it is enabled. This lets you stage the trunk and its registration Contact override before the first registration.

1. Open **Settings → Trunk → Trunks**. Edit the existing trunk or choose **Add new**. For a new **Trunk System Name**, use an internal ID containing a letter, such as `trunk_1004`. Use `1004` as the **Trunk Title / Description**. Keep the existing system name when updating a working trunk.
2. In **Basic**, enter the IP and port in separate fields and select **UDP**. Leave **SIP Outbound Proxy** blank.
3. In **Auth**, choose **Outbound registration (we register to provider)**. Enter `1004` exactly as the **SIP Username (Auth Username)** and enter the current SIP password.
4. In **Caller ID**, set **From User** to `1004`. Leave **Default Outbound Caller ID** blank for this AiPBX version so it writes the explicit endpoint From and Contact settings. Leave **From Domain** blank to keep the registration pointed at the configured IP and port. Leave PAI, RPID, display name and extra SIP headers off for this profile. Save the trunk.
5. In **Settings → PBX → Advanced Config**, add or edit the override for the trunk's generated registration object. Select **File** `pjsip.conf`, **Applies to** **One object**, **Type** `registration`, and the actual **Object name** `<system-name>-reg`. For example, a new trunk named `trunk_1004` uses `trunk_1004-reg`. Enter the following in **Options** and save the active entry.

   ```ini
   contact_user=1004
   ```

6. Apply the pending changes and check the override shows **Applied**. Check **Troubleshooting → Registrations** for **Registered**. Registration and OPTIONS reachability are separate indicators.

The **Trunk System Name** identifies an internal Asterisk object. In `sip:1004@103.174.152.115:5060`, `sip:` is the URI scheme and `1004` is the user. The carrier-facing From, Contact and Digest username use just the account digits. Check the actual SIP message when a server log displays the internal name.

## Set up the agent and outbound route

1. Open **Settings → PBX → Extensions**. Create or select an extension for the agent and set **Outbound Route Group**. The staging extension used group `1`. Give the agent their own AiPBX portal login and allow the intended outbound calls.
2. Open **Settings → Trunk → Routes → Outbound**. Add one active route with the exact approved test destination as **Match Pattern**. Set **Route Group** to the same group as the agent's extension. Select trunk `1004` under **Trunks**. Leave prepend, append and Caller ID override blank and both strip fields at `0` for the first test.
3. Save and apply. Check the exact route before dialing. The sample `_0X.` route can send other numbers to the disabled example trunk. Review or replace that sample before expanding customer dialing. For `+880` or another format, use an approved route or normalization and verify the digits sent to the carrier.
4. Have the agent sign in and open **Operations → My Phone** at `/my-phone`. Confirm **WebRTC Online** and allow the microphone for the trusted PBX site. Enter the exact approved destination in the top **Number/Name** field and press **Enter**. Confirm the remote phone rings, then complete an answered test with audio in both directions.

## Verify and troubleshoot

The administrator can check the live Asterisk configuration with the following read-only commands. Substitute the actual object names, dialed digits and route group.

```bash
sudo asterisk -rx 'pjsip show registrations'
sudo asterisk -rx 'pjsip show endpoint TRUNK_SYSTEM_NAME'
sudo asterisk -rx 'pjsip show registration REGISTRATION_OBJECT'
sudo asterisk -rx 'dialplan show TEST_NUMBER@from-internal-outbound-1'
```

| Symptom | Check |
| --- | --- |
| **Not Found** in My Phone | Check the exact number, extension's route group, active trunk and Apply status. If the call record shows the example trunk and no outbound channel, fix the route before investigating the carrier. |
| **401 Unauthorized** | The first `401` can be a Digest challenge. Check the authenticated retry. Repeated challenges or a final refusal warrant checking the SIP username, secret and carrier policy. |
| **408 Request Timeout** | Verify IP, port, UDP and source network. If cellular works and Wi-Fi times out, compare the network paths and ask the carrier whether it saw the REGISTER from the site. Pause retries during a provider hold. |
| **Registered, but calling fails** | Check outbound permission, the loaded route and the INVITE response. Verify From, Contact and Digest against `1004` where present. Redact private data from any trace. |
| **Ringing or 183 Session Progress** | Confirm the destination actually rang. An answered call and speech in both directions are separate acceptance checks. |

In staging, REGISTER and OPTIONS returned `200 OK` after the identity fix. The captured outbound INVITE used `1004` in From, Contact and Digest and received `183 Session Progress` after authentication. Two approved national-format browser calls rang after their exact routes were applied. Two-way audio and live `+880` dialing still require acceptance tests.

See the [customer installation field guide](docs/customer-installation-field-guide.md) for the wider installation and troubleshooting workflow and [Advanced Configuration](docs/advanced-config.md) for PJSIP overrides.
