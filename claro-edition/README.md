# Claro Edition — XZ005-G6 v1.0

**Release candidate — not a public installation release.** Independent project, not affiliated with TP-Link or Claro. The original toolbox documentation in `main` describes a different firmware and ISP; do not mix the two procedures.

## Compatibility

- TP-Link XZ005-G6 hardware v1.0; firmware base `0.4.0 3.0.0 v6066.0 Build 260701 Rel.53824n`.
- Claro FTTH, GPON bridge, internet-only VLAN 11, tested on one São Paulo installation. Other OLTs, regions, ISPs, IPTV, VoIP, EPON and XGS-PON are not qualified.
- Only use on a device you own or are authorized to manage. Do not copy other subscribers' identifiers.

## Qualification status

The signed development candidate was installed on the test ONU and its rootfs readback matched the signed image. Short IPv4/IPv6 connectivity checks passed. The adaptive clock was physically accepted on the preceding candidate; accelerated scheduling on the final candidate is still being qualified. Native UI visual defects were found during physical review (header alignment, registration and VLAN buttons, device information and System Log layout). HTTPS password-session provisioning and direct authenticated browser access, local logging configuration readback and persistent acceptance of the final firmware are not yet qualified.

**Do not install the development image as a stable release.** The installed candidate still has an automatic recovery transition pending acceptance. Keep recovery materials and a physical management path available.

## Intended distribution

Publish original project source and reproducible patches, build/test instructions and recovery documentation. Redistribution of vendor firmware or SDK components requires applicable permission; do not assume it. Never publish private signing or TLS keys, password verifiers, personal certificates, raw flash backups, live configuration, tokens, subscriber serials or private diagnostics. A locally generated CA's public certificate is for the administrator who created that identity, not a universal trust anchor. The intended HTTPS design uses one local public CA certificate and authenticated sessions; until provisioned and validated, the existing mTLS fallback remains in place.

## Release gates

- [ ] Validate corrected native UI on the actual device and browsers.
- [ ] Provision and validate password sessions over direct HTTPS; reject anonymous administrative requests.
- [ ] Verify logging configuration changes and bounded storage.
- [ ] Verify clock acquisition and stable maintenance, IPv4 and IPv6, OMCI, and SSH recovery access.
- [ ] Rebuild and sign the corrected candidate; validate exact partition geometry and recovery path.
- [ ] Physical qualification, persistent acceptance and controlled reboot validation.
- [ ] Complete source/license review and publish reproducible installation and recovery documentation.

No public release or installable image is provided by this document.
