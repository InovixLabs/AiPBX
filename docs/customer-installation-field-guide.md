# AiPBX installation field guide

Use this checklist from pre-installation through the first answered customer call. See [Installation and Deployment](../INSTALL.md) for the full installer procedure and the requirements for the release you plan to deploy.

## 1. Site preparation and installation

1. Prepare a dedicated 64-bit Ubuntu Server 26.04 LTS or later on amd64 or arm64. Check CPU, memory and disk against [the install requirements](../INSTALL.md#system-requirements). Record the OS, kernel and exact AiPBX release or commit.
2. Arrange a maintenance window, console access and a tested backup. Inventory existing listeners and services before using a shared host. AiPBX manages Apache, nginx, MariaDB, Asterisk, coturn and firewalld as part of installation.
3. Collect the carrier's registrar and port, transport, registration method, SIP username, authentication username, outbound number format, permitted caller ID, DIDs, codecs, DTMF and source-IP restrictions. Ask whether the carrier allows concurrent registrations. Store secrets in the customer's approved vault.
4. Follow the documented installer path for a fresh host. For a reproducible source install, check out the reviewed release in `/opt/aipbx` and run `sudo bash install.sh`. On an installed system use `sudo aipbx-update --check` before planning an update. Back up the configuration, database and credentials before updating.
5. Verify package state and core services. Open the HTTPS portal and sign in using the initial `admin` credentials in the root-only `/root/aipbx-credentials.txt`. Configure a trusted certificate for the customer portal before handover. Protect the installation log and avoid copying any installer output that contains secrets.

```bash
cat /etc/os-release
uname -r
cat /opt/aipbx/VERSION
sudo dpkg --audit
systemctl is-active asterisk mariadb nginx apache2 coturn aipbx-chat
sudo aipbx-selftest
```

An interrupted Ubuntu upgrade may leave details under `/var/log/dist-upgrade/`. Read `main.log`, verify whether an upgrade is still running, and check package state before a retry. On a shared host, a port 80 conflict can appear while the installer adjusts the Apache/nginx layout. Check the final listeners and service status with `sudo ss -lntp` and `sudo apache2ctl configtest`. Check that required services such as SSH and LAN file sharing remain accessible after the firewall changes. Limit any restored firewall access to approved networks.

If `aipbx-chat` reports systemd `203/EXEC` and `Permission denied`, inspect the owner and mode of the executable in the service's `ExecStart` path. A staging installation launched with `umask 077` produced a Go binary with mode `0700`. Restoring execute access for the service user fixed it. Use the normal installer permissions and a pre-created root-only file to protect the installation log when needed.

## 2. Browser phone and authenticated SIP trunk

1. Create or select a PBX extension under **Settings → PBX → Extensions**, assign its route group, and confirm the user's dial permissions. Sign in as that extension's portal user. In **Operations → My Phone**, check that **WebRTC** is online and the browser can use the microphone. A separate SIP device can be offline while the browser phone is online.
2. Open **Settings → Trunk → Trunks** (`/trunks`). Add a trunk or edit the existing one. On **Basic**, put the provider's host or IP and port into their respective fields. Select the supplied transport and codecs. Fill in an outbound proxy only if the provider requires one.
3. On **Auth**, select **Connection Mode → Outbound registration (we register to provider)** for a provider-issued SIP login. Enter the provider's **SIP Username (Auth Username)** and secret. Use the SIP credentials the provider issued for this service. **Inbound registration** is for a peer that registers to AiPBX.
4. For a carrier that requires a fixed numeric identity, complete the settings below before enabling recurring registration. If the provider supplies a no-STUN profile, preserve that setting for the direct SIP test. Browser ICE/TURN and the portal's on-demand NAT check are separate settings. Follow [WebRTC, NAT and TURN](webrtc-nat.md) for those paths.

### Fixed SIP identity in the web portal

The settings below use `1004` as the example account. Substitute the account that the carrier specified for this trunk. AiPBX 1.82.9 supports this setup from the portal.

| Where | Setting | Example and effect |
| --- | --- | --- |
| **Trunks → Basic** | **Trunk System Name** | `trunk_1004` for a new trunk. This is the internal Asterisk object ID. New or renamed IDs require at least one letter to avoid collisions with numbered extensions. Keep a working trunk's internal name when updating its SIP identity. |
| **Trunks → Basic** | **Trunk Title / Description** | `1004` is a suitable display label. |
| **Trunks → Auth** | **SIP Username (Auth Username)** | `1004` is the Digest username for this profile. Enter the value exactly as issued, without adding an internal name or a prefix. |
| **Trunks → Caller ID** | **From User (User in From Header)** | `1004` sets the fixed user part of outbound From and the generated endpoint Contact. For this tested release and profile, leave **Default Outbound Caller ID** empty. A value equal to **From User** suppresses these explicit endpoint options in the generator. Set **From Domain** only if prescribed by the provider, since this release also uses it for the registration URI. |

In `sip:1004@registrar.example.com`, `sip:` is the SIP URI scheme and `1004` is the user portion. In `sip:sip-1004@registrar.example.com`, the user portion is `sip-1004`. It would be a mismatch when the carrier requires `1004`. A name such as `trunk_1004` may appear in server logs or object lists as a local identifier. Inspect the header values in the carrier-facing packets.

For a provider that also requires the same **REGISTER Contact** user, stage the trunk and its registration override together. Use manual Apply in **Pending Changes** so the new settings reach Asterisk together.

1. In **Trunks → Caller ID**, turn off **Send P-Asserted-Identity (PAI)** and **Send Remote-Party-ID (RPID)** for this profile unless the carrier requires them. Leave **Trunks → Advanced → Extra SIP headers on outgoing calls** empty if the carrier requests no additions. Save the trunk.
2. Go to **Settings → PBX → Advanced Config** (`/advanced-config`) and choose **Add** or edit the existing override for this object. Set **File** to `pjsip.conf`, **Applies to** to **One object**, and **Type** to `registration`. For **Object name**, enter the exact internal trunk name followed by `-reg`, for example `trunk_1004-reg`. Confirm the object in the registration list after Apply.
3. Add `contact_user=1004` in **Options** and keep the entry active. Save the entry. This targets the outbound registration object. Endpoint Contact settings control requests such as INVITE and OPTIONS separately. See [Advanced Configuration](advanced-config.md#adding-options) and [Asterisk outbound registration options](https://docs.asterisk.org/Asterisk_22_Documentation/API_Documentation/Module_Configuration/res_pjsip_outbound_registration/).
4. Select **Apply** from **Pending Changes**. Confirm the changes applied before testing.

Use **Troubleshooting → Registrations** to check registration and OPTIONS reachability separately. Trace one carrier-facing transaction for each method. In REGISTER, check the account in From, To and Contact, the Digest username after a challenge and the final response. In OPTIONS, check From and any Contact present. In INVITE, check the destination in the Request-URI and the account in From, Contact and Digest, where present. Check any PAI, RPID or custom headers against the carrier's requirements. Stop retries and ask the carrier before retesting if it reports a hold or temporary block.

This profile needs no rebuild. If the workflow becomes common across deployments, a future opt-in trunk preset could expose separate endpoint and registration Contact fields and require the assigned user values before enabling registration. Keep the current behavior for carriers that use different auth and caller identities.

## 3. First outbound route and call

1. Open **Settings → Trunk → Routes → Outbound** (`/outbound-routes`). Create an active route whose pattern is one literal, approved test number. Use the test extension's route group, which defaults to `1`. Choose the real active trunk explicitly. For the initial test, leave rewriting and caller-ID overrides blank unless the provider requires them.
2. Review any example route that can match the test number. A wildcard such as `_0X.` can route other numbers to the disabled `example_provider` endpoint. A literal match takes precedence within the same group. Replace or disable the sample when moving to the approved production patterns.
3. Save and apply. Verify the exact digits and group in Asterisk. If users dial both national and international formats, make each input match an approved route or normalize before route selection. Confirm the digits in the carrier INVITE as well. A national literal match does not cover its `+country` alias.
4. On **My Phone**, open the header quick dial, enter the authorized test number and press Enter. Record the timestamp, dialed format, browser status, call report, destination channel, upstream SIP response and whether the recipient's phone rang. Calling from history can reuse the format in that entry.
5. Answer the call and speak in both directions to verify audio. Then test the agreed caller ID, DTMF, inbound DID and destination, and any hold, transfer, recording or failover requirements. Document which tests pass.

The following commands are read-only. Use the actual loaded object names and substitute your approved destination and route group.

```bash
sudo asterisk -rx 'pjsip show registrations'
sudo asterisk -rx 'pjsip show contacts'
sudo asterisk -rx 'pjsip show endpoint TRUNK_OBJECT'
sudo asterisk -rx 'pjsip show aor AOR_OBJECT'
sudo asterisk -rx 'dialplan show TEST_NUMBER@from-internal-outbound-1'
```

## 4. Troubleshooting by symptom

| Symptom | What to check |
| --- | --- |
| Browser says **Not Found** | Find the corresponding Asterisk log and call detail record (CDR). If the CDR points to the example trunk, has no outbound destination channel and the log says the endpoint was unavailable, fix the matched route, group and trunk. If an INVITE went to the carrier and it returned the 404, check the called number format and carrier routing. |
| Browser is online but the new attempt has no matching CDR | Confirm the attempt timestamp, exact digits, extension and tenant. Check the browser's WebRTC session, microphone permission, console and the Asterisk SIP logs. An online status and the start toast show different stages from a call appearing in Asterisk. |
| Registration says **Registered** but the call fails | Identify the SIP method. `200 OK` to REGISTER verifies registration. OPTIONS checks reachability, while INVITE exercises caller identity, dialed format and carrier outbound policy. Inspect the response to the authenticated INVITE. |
| `401` or `407` | The first response can be a Digest challenge. Look for an authenticated retry and the response it received. A repeated challenge, final refusal or `PJSIP_EFAILEDCREDENTIAL` warrants checking the auth username, secret, realm and carrier policy. `Auth object … could not be found` points to the loaded local configuration, so check Apply and the matching auth object first. |
| `408` on Wi-Fi while cellular works in Zoiper | Use the same phone, account, host, port and transport for both tests. Ensure Wi-Fi is the actual path when testing it. Compare the router WAN IPv4 with the public IPv4 observed from the same network. A private or shared WAN address, or an unexpected mismatch, can indicate upstream NAT. Confirm the ISP topology and ask the provider whether it received the timestamped packet and whether it accepts that source IP. Check SIP ALG on Deco and any upstream router. Retry once after an approved adjustment and confirm the result. |
| No response to REGISTER | Confirm carrier host, port and transport. Observe whether the request leaves the PBX and whether a reply returns. Check both local and upstream filtering, carrier ACL or temporary bans, and account-registration limits. Pause retries while the provider investigates. |
| Status says Disabled but the previous connection still appears active | Apply the disable, then inspect `pjsip show registrations`, the endpoint and AOR in the running Asterisk. Observe for at least one previous retry or qualify interval and verify that recurring REGISTER and OPTIONS stop. A final unregister with an expiry of zero may appear. |
| Need to keep a trunk active without auto-registration or OPTIONS | Use the connection mode prescribed by the provider. A trunk with outbound registration removed can still have OPTIONS qualify enabled. Where appropriate, set `qualify_frequency=0` on the existing AOR through **Advanced Configuration** and verify the effective value. In the tested release, a zero in the trunk form can fall back to the default interval in generated config. Disable the whole trunk and apply if the carrier asks for all recurring traffic to stop. |
| Rings or answers with no audio, or audio only one way | Test one answered call and inspect both RTP directions. Check **PBX Settings → PJSIP & Net** for the actual public and local networks, the deployment's RTP range and the WebRTC/TURN path. The on-demand NAT check uses public STUN to discover an address and cannot see upstream router rules. Open only the required ports to the approved sources. |
| Browser shows **Canceled** after the operator hangs up while ringing | Match the timestamp to the trace and CDR. A caller cancel can produce `487 Request Terminated` for the INVITE and a `NO ANSWER` CDR even when the destination rang. |

### Narrow SIP trace and comparison

Use [Troubleshooting → SIP traffic](troubleshooting.md#sip-traffic) or a short administrator-controlled packet capture filtered to the registrar IP and SIP signaling port. Compare the same account, network and dial string if using a softphone as the reference. For REGISTER or INVITE, inspect the Request-URI, From, Contact, Authorization username, To, PAI/RPID, custom headers, response and retransmissions. Compare SDP codecs and media addresses when troubleshooting audio. Disable capture after one test and share a redacted summary by default. Treat raw captures, CDRs, Digest data and recordings as sensitive.

An isolated SIP peer can check Asterisk's INVITE and Digest retry without dialing the provider. A direct Asterisk originate tests the chosen channel path and can bypass the browser extension and route. Repeat the verification from My Phone to test the real route and browser path.

## 5. Staging findings and handover

| Check | Result in the staging rehearsal |
| --- | --- |
| Platform and install | Ubuntu upgraded from 24.04.5 LTS to 26.04.1 LTS. Kernel `7.0.0-44-generic` and AiPBX `1.82.9` at `fba3d693` were recorded. Package audit was clear after reboot. The first upgrade abort had no established cause. Review upgrade prompts about GRUB, third-party packages and obsolete packages before accepting changes. |
| Services | The installer exited successfully. The six core services were active after the chat executable permissions fix. SSH, Docker and Samba were checked. HTTPS was reachable from a second LAN computer with the staging certificate. The health check warned that a daily backup had yet to run. |
| SIP registration and client comparison | Zoiper registered and placed a call on cellular. An earlier Wi-Fi test timed out even after a Deco SIP ALG change, and a later test registered on Wi-Fi. On the PBX, confirmed REGISTER and OPTIONS returned `200 OK` after applying the carrier's required identity settings. The earlier Wi-Fi timeout cause was never isolated. |
| SIP identity and carrier restriction | An earlier OPTIONS trace showed the internal trunk ID in From and Contact. The operator reported that the carrier restricted service. The carrier's reason for applying the restriction was not independently verified. After applying the fixed-identity settings, REGISTER and OPTIONS traces used the assigned account and received `200 OK`. |
| Browser outbound route | Two calls hit the disabled example trunk and failed before reaching the carrier. An exact national-number route in the extension's route group selected the real trunk. The live INVITE used the assigned account in From, Contact and Digest, with PAI, RPID and custom `X-` headers absent. After the initial Digest challenge, the carrier returned `100 Trying` and `183 Session Progress`. The recipient confirmed ringing. A second approved national-format number later rang after its own exact route was added. |
| Remaining call checks | The traced test ended during ringing. Answer and two-way audio remain unverified. The national and `+880` forms were checked against a local simulator, and only the national format was dialed live. One browser failure report had no new matching CDR at the time of the check. Reproduce that failure with the exact digits and timestamp before drawing a conclusion. |

Handover should record the deployed version, approved dial patterns and caller IDs, provider support contact, backup and restore results, certificate renewal, recording retention, emergency calling validation and outstanding tests. Include customer acceptance only after an answered test with audio in both directions.

References: [AiPBX trunk configuration](trunks.md), [Outbound routes](outbound-routes.md), [Number normalization](number-normalization.md), [Advanced Configuration](advanced-config.md), [SIP standard (RFC 3261)](https://www.rfc-editor.org/rfc/rfc3261).
