<p align="center">
  <img src="docs/assets/header.gif" alt="AD to Entra ID Sync: connect on-premises Active Directory to Microsoft Entra ID" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Entra-Connect%20Sync-0078D4?logo=microsoft&logoColor=white" alt="Microsoft Entra Connect Sync">
  <img src="https://img.shields.io/badge/Windows%20Server-Active%20Directory-0078D4?logo=windows&logoColor=white" alt="Windows Server Active Directory">
  <img src="https://img.shields.io/badge/type-guide-lightgrey" alt="Guide">
  <img src="https://img.shields.io/badge/reviewed-December%202026-blue" alt="Reviewed December 2026">
</p>

# Connecting Windows Active Directory to Microsoft Entra ID

A walkthrough (video and blog post) of syncing an on-premises **Active Directory** domain to **Microsoft Entra ID** with **Microsoft Entra Connect Sync**. It builds on the lab from [Deploying Traditional Active Directory in Azure](https://github.com/DuseTrive/Deploying-Traditional-Active-Directory-in-Azure) (two domain controllers, DC01 and DC02, on Windows Server 2019).

> [!NOTE]
> **Names have changed since this guide was recorded (2023).** Azure Active Directory is now **Microsoft Entra ID**, and Azure AD Connect is now **Microsoft Entra Connect Sync**. The steps are the same idea; the portal and installer screens look different. Notes marked "Update" below list what has changed.

<p align="center">
  <img width="60%" src="https://user-images.githubusercontent.com/78523790/228018030-fd22762e-9163-41f2-a6c9-e14dc33a517b.png" alt="Diagram: on-premises Active Directory synced to Microsoft Entra ID">
</p>

<p align="center">
  <img src="docs/assets/usage.gif" alt="PowerShell: Get-ADSyncScheduler, then Start-ADSyncSyncCycle -PolicyType Delta" width="80%">
</p>

## Technologies

- Microsoft Azure (virtual machines)
- Windows Server 2019 with Active Directory Domain Services
- Microsoft Entra ID (formerly Azure Active Directory)
- Microsoft Entra Connect Sync (formerly Azure AD Connect)

## Steps

1. **Create an admin account in Microsoft Entra ID** for the installer to use.
   - *Update:* since Entra Connect version 2.0.3.0 an account with the **Hybrid Identity Administrator** role is enough to install it. Global Administrator is only needed if you also set up pass-through authentication, seamless single sign-on or self-service password reset.
2. **Download and install Microsoft Entra Connect Sync** on a domain-joined Windows Server.
   - *Update:* the installer is now only downloaded from the **Microsoft Entra admin center** (Microsoft Entra Connect > Get started > Manage). Old download links for Azure AD Connect no longer apply.
   - *Update:* the server needs .NET Framework 4.7.2 or later and TLS 1.2. Microsoft recommends Windows Server 2025 or 2022; Windows Server 2019 is in extended support until January 2029.
   - *Update:* the original guide installs it on both DC01 and DC02. **Only one server may sync actively.** If you install a second one for failover, turn on **staging mode** on it during setup. Microsoft also says to treat the Entra Connect server as a **Tier 0** asset and secure admin access to it, so a dedicated member server is the cleaner choice outside a lab.
3. **Configure Entra Connect**: sign in with the account from step 1, connect your AD forest, pick the OUs to sync and choose the sign-in method (for example password hash synchronisation).
4. **Test the sync**: on the Entra Connect server, check the schedule and run a delta sync, then confirm your AD users appear in the Microsoft Entra admin center under **Users**.

   ```powershell
   Get-ADSyncScheduler
   Start-ADSyncSyncCycle -PolicyType Delta
   ```

## Keep it running

- **Stay on a supported version.** Entra Connect Sync versions **earlier than 2.5.79.0 stopped syncing on 30 September 2026**. The newest release when this page was reviewed was **2.6.92.0** (September 2026). Check the [version history](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-version-history) and turn on auto-upgrade where your setup supports it.
- **Lighter option:** for simple single-forest setups, [Microsoft Entra Cloud Sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync) uses small agents instead of a full sync server.

## Walkthrough video

<a href="https://www.youtube.com/watch?v=fRC-G0UqOMA">
  <img src="https://img.youtube.com/vi/fRC-G0UqOMA/0.jpg" width="50%" alt="YouTube: Connecting Windows Active Directory to Azure Active Directory">
</a>

The video was recorded with the 2023 Azure AD Connect installer.

## Read more

- Blog post: [Connecting Windows Active Directory to Azure Active Directory](https://medium.com/@sahanwije/connecting-windows-active-directory-to-azure-active-directory-fb03e721917b) <img src="https://img.shields.io/badge/Medium-12100E?logo=medium&logoColor=white" alt="Medium">
- Microsoft: [Entra Connect prerequisites](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-prerequisites)
- Microsoft: [Staging server and disaster recovery](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sync-staging-server)

## Checked and not checked

Checked against Microsoft Learn on 19 December 2026: the product names, installer download location, admin role, .NET and TLS requirements, one-active-server rule, version cut-off and latest version, and the Windows Server 2019 support date.

Not checked: the exact screens and wording in the current installer wizard, and the step-by-step detail in the video and blog post.

## Security notes

- Use placeholders such as `corp.contoso.com` and `admin@contoso.onmicrosoft.com` in any notes you add. Don't publish real tenant IDs, domain names or admin accounts.
- Remove admin roles from the setup account when you no longer need them.

## License

No licence file yet. Ask the owner before reusing the content.
