<p align="center">
  <img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory logo" />
</p>

<h1 align="center">🏢 On-Premises Active Directory Deployed in the Cloud (Azure)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Microsoft Azure" />
  <img src="https://img.shields.io/badge/Windows_Server_2022-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server 2022" />
  <img src="https://img.shields.io/badge/Windows_10-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10" />
  <img src="https://img.shields.io/badge/Active_Directory-003366?style=for-the-badge&logo=microsoft&logoColor=white" alt="Active Directory" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
</p>

## 📖 Overview

This project deploys a working **on-premises-style Active Directory environment** on Azure Virtual Machines. Building on the prepared `DC-1` and `Client-1` VMs, it covers installing **Active Directory Domain Services**, promoting `DC-1` to a **Domain Controller**, organizing the directory with **Organizational Units (OUs)**, creating a domain admin, **joining `Client-1` to the domain**, enabling **Remote Desktop for non-admin users**, and **bulk-creating users with PowerShell**.

> **Part of a series:** This lab continues from my Preparing Active Directory Infrastructure in Azure project, where `DC-1` got a static IP and `Client-1`'s DNS was pointed at `DC-1`.

---

## 🧰 Environments and Technologies Used

| Category | Technology |
|---|---|
| Cloud platform | Microsoft Azure (Virtual Machines / Compute) |
| Remote access | Remote Desktop (RDP) |
| Directory service | Active Directory Domain Services (AD DS) |
| Management tools | Server Manager, Active Directory Users and Computers (ADUC) |
| Automation | PowerShell ISE |

## 💻 Operating Systems Used

| VM | Role | Operating System |
|---|---|---|
| `DC-1` | Domain Controller | Windows Server 2022 |
| `Client-1` | Domain-joined workstation | Windows 10 (21H2) |

## 🎯 Skills Demonstrated

- Installing AD DS and promoting a server to Domain Controller in a new forest
- Designing an OU structure and creating domain admin accounts
- Joining a Windows client to a domain
- Granting Remote Desktop access to non-administrative domain users
- Automating bulk user creation with PowerShell

---

## 🗺️ Domain Structure

```mermaid
flowchart TB
    D["🌐 mydomain.com"]
    D --> E["📁 _EMPLOYEES"]
    D --> A["📁 _ADMINS"]
    D --> C["📁 _CLIENTS"]
    E --> U["👥 Users created by<br/>PowerShell script"]
    A --> J["🧑‍💻 Jane Doe<br/>jane_admin<br/>(Domain Admins group)"]
    C --> CL["💻 Client-1"]
```

## 🔄 Deployment Workflow

```mermaid
flowchart LR
    S1["1. Install AD DS<br/>+ promote DC-1"] --> S2["2. Create OUs<br/>+ domain admin"] --> S3["3. Join Client-1<br/>to the domain"] --> S4["4. Enable RDP for<br/>domain users"] --> S5["5. Bulk-create users<br/>with PowerShell"]
```

## 🔗 How Client-1 Joins the Domain

```mermaid
sequenceDiagram
    participant C as 💻 Client-1
    participant DC as 🖥️ DC-1 (DNS + AD DS)
    C->>DC: DNS lookup: where is mydomain.com?
    DC-->>C: Domain Controller found (DC-1)
    C->>DC: Join request (with jane_admin credentials)
    DC-->>C: ✅ Computer account created
    Note over C: Restart Client-1
    Note over DC: Client-1 appears in ADUC → Computers
```

---

## 🪜 Deployment and Configuration Steps

### Step 1: Install Active Directory

1. **Log in to `DC-1`** with the local admin account created with the VM (for example, `labuser`).
2. **Install Active Directory Domain Services:** in **Server Manager**, select **Add Roles and Features** and install the **Active Directory Domain Services** role.
3. **Promote `DC-1` to a Domain Controller:** add a **new forest** with the domain name `mydomain.com` (or any name you prefer), then restart the server.
4. **Log back in to `DC-1` as a domain user:** `mydomain.com\labuser`

<p align="center">
  <img width="49%" alt="Step 1: Logged in to DC-1" src="https://github.com/user-attachments/assets/7e95a0fa-ca14-4f35-bed5-919977a8ddf8" />
  <img width="49%" alt="Step 1: Server Manager" src="https://github.com/user-attachments/assets/0ec387dc-42d8-4706-b578-d2ca178eefce" />
</p>
<p align="center">
  <img width="49%" alt="Step 1: Server Manager dashboard" src="https://github.com/user-attachments/assets/9ffbb54e-d477-4ae2-8691-aa65d5fb6a34" />
  <img width="49%" alt="Step 1: Add Roles and Features" src="https://github.com/user-attachments/assets/a551088b-220e-4eec-8712-ed306b0ea8c4" />
</p>

#### 📸 Walkthrough

In **Server Manager** on `DC-1`, open **Add Roles and Features** and select **Active Directory Domain Services**.

<p align="center">
  <img width="49%" alt="Step 1: Add Roles and Features wizard" src="https://github.com/user-attachments/assets/f6b5c0b8-3c85-49d5-8503-1fe5ddd2c68e" />
  <img width="49%" alt="Step 1: Selecting the server" src="https://github.com/user-attachments/assets/b7a157c9-38f2-408e-b288-791979bc8923" />
</p>
<p align="center">
  <img width="49%" alt="Step 1: Selecting Active Directory Domain Services" src="https://github.com/user-attachments/assets/6498ff13-8592-416e-a8b3-355eed4cc315" />
  <img width="49%" alt="Step 1: Confirming installation" src="https://github.com/user-attachments/assets/e997eae4-391c-4924-9016-6af19ae14984" />
</p>
<p align="center">
  <img width="49%" alt="Step 1: AD DS installation complete" src="https://github.com/user-attachments/assets/c7c7f8b5-33ae-4a90-ae8e-18457ca999a9" />
</p>

After AD DS installs, **promote `DC-1` to a Domain Controller** by adding a new forest named `mydomain.com`.

<p align="center">
  <img width="49%" alt="Step 1: Promote this server to a domain controller" src="https://github.com/user-attachments/assets/98afb894-9e7e-4125-b86e-2c682015a7c5" />
  <img width="49%" alt="Step 1: Add a new forest named mydomain.com" src="https://github.com/user-attachments/assets/787f8f4f-ac21-4510-8dcd-c57aef940ab6" />
</p>
<p align="center">
  <img width="49%" alt="Step 1: Domain Controller options" src="https://github.com/user-attachments/assets/328964e1-4ed6-43d8-ba65-660c22662479" />
</p>

After the VM restarts, log back in as **`mydomain.com\labuser`**.

<p align="center">
  <img width="600" alt="Step 1: Logging in as mydomain.com\labuser" src="https://github.com/user-attachments/assets/996c2818-1b05-461e-b0e2-78a426806969" />
</p>

---

### Step 2: Create a Domain Admin User

1. Open **Active Directory Users and Computers (ADUC)**.
2. **Create Organizational Units (OUs):** `_EMPLOYEES` and `_ADMINS`.
3. **Create an admin user** in `_ADMINS`:

   | Field | Value |
   |---|---|
   | Full name | Jane Doe |
   | Username | `jane_admin` |
   | Password | A strong password of your choice |

4. **Add `jane_admin` to the `Domain Admins` security group.**
5. **Log out of `DC-1` and log back in as `mydomain.com\jane_admin`.** Use this account as the admin account from now on.

<p align="center">
  <img width="600" alt="Step 2: Active Directory Users and Computers" src="https://github.com/user-attachments/assets/f753062c-f90c-4d0b-8345-c41422fd2c5b" />
</p>

#### 📸 Walkthrough

Created Organizational Units to structure directory objects:

**`_EMPLOYEES`**: for general employee accounts

<p align="center">
  <img width="600" alt="Step 2: Creating the _EMPLOYEES OU" src="https://github.com/user-attachments/assets/8253aa91-adf9-4c0a-8deb-af32294893e3" />
</p>

**`_ADMINS`**: for administrative accounts

<p align="center">
  <img width="600" alt="Step 2: Creating the _ADMINS OU" src="https://github.com/user-attachments/assets/05f4cb7f-aec0-4866-8f69-8625231a8f6a" />
</p>

Inside `_ADMINS`, created the user **Jane Doe** (`jane_admin`).

<p align="center">
  <img width="49%" alt="Step 2: Creating the user Jane Doe" src="https://github.com/user-attachments/assets/c4d2cc8c-ee1d-4578-a28c-d0bf09656e9f" />
  <img width="49%" alt="Step 2: jane_admin created in _ADMINS" src="https://github.com/user-attachments/assets/0bfaa8c2-2cc6-48dc-b85c-ef6ed01989bf" />
</p>

Added `jane_admin` to the **Domain Admins** security group to grant administrative privileges.

<p align="center">
  <img width="600" alt="Step 2: Adding jane_admin to Domain Admins" src="https://github.com/user-attachments/assets/c45a698a-166b-4f2c-9053-97a14a7f6d94" />
</p>

---

### Step 3: Join Client-1 to the Domain

1. **Log in to `Client-1` as the local admin** (`labuser`).
2. **Join `Client-1` to the domain:** open **System Properties → Change**, select **Domain**, enter `mydomain.com`, and provide the `jane_admin` credentials when asked.
3. **Restart `Client-1`** after joining.
4. **Verify in ADUC:** on `DC-1`, confirm `Client-1` appears in the **Computers** container.
5. **Organize `Client-1`:** create an OU named `_CLIENTS` and drag `Client-1` into it.

> 💡 The domain join only works because `Client-1`'s DNS points to `DC-1` (set up in the previous lab). That's how the client finds the domain.

#### 📸 Walkthrough

Logged out of `DC-1` and signed back in with the new domain admin account, `mydomain.com\jane_admin`. Then logged in to `Client-1` as the original local admin (`labuser`) and joined it to the domain.

<p align="center">
  <img width="49%" alt="Step 3: System Properties on Client-1" src="https://github.com/user-attachments/assets/4ec13030-de1b-4b94-a957-f1f54240bccf" />
  <img width="49%" alt="Step 3: Joining the mydomain.com domain" src="https://github.com/user-attachments/assets/135cb99b-6d41-4a9f-b68b-4079782ecac1" />
</p>
<p align="center">
  <img width="49%" alt="Step 3: Welcome to the mydomain.com domain" src="https://github.com/user-attachments/assets/562381ed-df4c-4db4-8b1f-e1d046f1c591" />
</p>

After restarting, `Client-1` appears in **ADUC** under the **Computers** container on `DC-1`.

<p align="center">
  <img width="600" alt="Step 3: Client-1 in the Computers container" src="https://github.com/user-attachments/assets/ce35f5c6-facc-49e6-b6c1-a1f37b7ace45" />
</p>

For better organization, created the `_CLIENTS` OU and moved `Client-1` into it.

<p align="center">
  <img width="49%" alt="Step 3: Creating the _CLIENTS OU" src="https://github.com/user-attachments/assets/f3fe7c76-a12e-4dcd-aceb-fec440fd94c1" />
  <img width="49%" alt="Step 3: Client-1 moved to _CLIENTS" src="https://github.com/user-attachments/assets/ecc0477b-5244-4d5d-99a1-71dc7ed19302" />
</p>

---

### Step 4: Set Up Remote Desktop for Non-Administrative Users on Client-1

1. **Log in to `Client-1` as `mydomain.com\jane_admin`.**
2. **Allow domain users to use Remote Desktop:** open **System Properties → Remote Desktop**, select **Select users that can remotely access this PC**, and add **Domain Users**.
3. **Test it:** non-administrative domain users can now log in to `Client-1` with Remote Desktop.

> 📝 In a real organization, this is usually set with **Group Policy** so it applies to many computers at once.

#### 📸 Walkthrough

Opened the **Remote Desktop** settings in System Properties while logged in as the domain admin, Jane Doe.

<p align="center">
  <img width="49%" alt="Step 4: Remote Desktop settings" src="https://github.com/user-attachments/assets/6ad01e46-72e9-4487-b24b-960f3a75f16d" />
  <img width="49%" alt="Step 4: Logged in as jane_admin" src="https://github.com/user-attachments/assets/c6847ab5-ee83-4b6a-913e-1a39c68e46cd" />
</p>
<p align="center">
  <img width="49%" alt="Step 4: Select Remote Desktop users" src="https://github.com/user-attachments/assets/08faee75-7ce5-476b-ab6b-792f34cafe85" />
  <img width="49%" alt="Step 4: Domain Users added" src="https://github.com/user-attachments/assets/b2b8518f-3101-41e0-85e6-58d38aa0b8c3" />
</p>

All domain users can now sign in to `Client-1` with Remote Desktop.

---

### Step 5: Create Users with PowerShell

1. **Log in to `DC-1` as `jane_admin`.**
2. **Open PowerShell ISE as Administrator.**
3. **Create users with a script:** create a new file, paste in the [user-creation script](https://github.com/joshmadakor1/AD_PS/blob/master/Generate-Names-Create-Users.ps1) (by Josh Madakor), and run it to create many user accounts.
4. **Verify in ADUC:** confirm the new accounts appear in the `_EMPLOYEES` OU.
5. **Test a login:** sign in to `Client-1` with one of the new accounts, using the password set in the script.

#### 📸 Walkthrough

Logged in to `DC-1` as `jane_admin`, opened PowerShell ISE as Administrator, and ran the script to create user accounts in the `_EMPLOYEES` OU.

<p align="center">
  <img width="600" alt="Step 5: Running the user-creation script in PowerShell ISE" src="https://github.com/user-attachments/assets/46714a87-3e2c-4dcd-8d25-02ac7a8b1976" />
</p>

After the script finished, opened **ADUC** to confirm all users were created in the intended OU.

<p align="center">
  <img width="600" alt="Step 5: New users in the _EMPLOYEES OU" src="https://github.com/user-attachments/assets/49c7de76-fc05-40e8-a75b-c38958c128a2" />
</p>

Finally, signed in to `Client-1` with one of the new accounts to confirm domain authentication and Remote Desktop access work.

---

## ✅ Conclusion

This lab deployed and configured a working Active Directory environment in Microsoft Azure. Using the prepared Domain Controller and client VMs, I installed **Active Directory Domain Services** and created a new domain, `mydomain.com`.

I organized the directory with **Organizational Units**, created an administrative account, **joined `Client-1` to the domain**, and gave domain users Remote Desktop access through **System Properties** (in production this is usually done with Group Policy).

To speed up user management, I used a **PowerShell script** to create many AD user accounts at once, then confirmed they worked by signing in to the client with one of them.

This lab gave hands-on experience deploying, managing and securing Active Directory, which are core skills for help desk, system administrator and cloud roles.
