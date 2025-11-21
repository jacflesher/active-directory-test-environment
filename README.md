# active-directory-test-environment


# ✅ **Option 1: Easiest — Use a Prebuilt AD Lab (Microsoft / Community Images)**

If you’re using **Hyper-V**, **VMware**, **VirtualBox**, or **Proxmox**, you can download or create small Windows Server VMs and turn one into a Domain Controller.

### Steps:

1. Install **Windows Server 2019/2022 Evaluation** (free 180-day trials):

   * Download from Microsoft Evaluation Center.
2. Add the “**Active Directory Domain Services**” role.
3. Promote the server to a new forest:

   * Example domain: `poc.local`
4. Optionally create a second VM as a domain-joined workstation.

This gives you a fully functional AD forest identical to production—perfect for automation testing.

---

# ✅ **Option 2: Use an Automated AD Lab Builder (Really Fast Setup)**

If you just want a domain to test scripts, these tools build whole AD labs for you.

### **1. AutomatedLab (PowerShell)**

* Open source
* Builds AD domains, Exchange, SQL, clients, etc.

Example config:

```powershell
Install-Module AutomatedLab -Force

New-LabDefinition -Name POCAD -DefaultVirtualizationEngine HyperV
Add-LabMachineDefinition -Name DC1 -Roles RootDC -DomainName poc.local
Install-Lab
```

In 10–20 minutes you have:

* Domain controller
* Domain admin account
* DHCP/DNS configured

Great for repeated rebuilds.

### **2. Microsoft “WSL + SAMBA AD” (Linux-based AD)**

If you don’t need Windows-specific features, Samba can simulate AD behavior.

---

# ✅ **Option 3: Create a “Fake AD” Using Samba (Linux Domain Controller)**

Samba can behave like a Windows AD Domain Controller. Good if your automation interacts with LDAP/Kerberos but not Windows-specific APIs.

Example (Ubuntu):

```bash
sudo apt install samba smbclient krb5-user winbind
sudo samba-tool domain provision --use-rfc2307 --interactive
```

Produces:

* A complete Kerberos realm
* LDAP directory
* Group Policy folders
  (Works for most automation tests, but not GPO processing or RSAT.)

---

# ✅ **Option 4: Use Cloud-based AD Labs (No Local Setup)**

### Microsoft Azure:

* Azure AD DS (managed domain)
* Or deploy a Windows Server VM and run AD DS

### AWS:

* AWS Managed Microsoft AD

### Benefits:

* Easy cleanup
* Good for CI/CD test automation



* A full PowerShell script to automatically deploy an AD domain
* A directory structure that mirrors your production
* Sample users/OUs/groups for automation testing

Just tell me what platform you’re using.
