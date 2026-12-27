# Design Document / وثيقة التصميم

## English

### 1. Purpose
This lab simulates the IT infrastructure of a small company (about 25 users in 3 departments) on a single laptop using VMware Workstation Pro. It is built to practice and document real system administration tasks: Active Directory, DNS, DHCP, Group Policy, file services, a Linux web server, backup and troubleshooting.

### 2. Host
| Item | Value |
|---|---|
| Laptop | Lenovo IdeaPad 5 |
| CPU | Intel Core i7-13620H |
| RAM | 16 GB |
| Storage | 512 GB SSD |
| Hypervisor | VMware Workstation Pro 25H2 |
| VM folder | `C:\VMs\corp-lab` |

### 3. Virtual Machines (planned)
| VM | OS | Role | vCPU | RAM | Disk |
|---|---|---|---|---|---|
| DC01 | Windows Server 2022 Standard (Desktop Experience) | Domain Controller: AD DS, DNS, DHCP; file server later | 2 | 3 GB | 60 GB |
| CLIENT01 | Windows 11 Enterprise (evaluation) | Domain-joined employee workstation | 2 | 4 GB | 60 GB |
| LINUX01 | Ubuntu Server 26.04 LTS | Internal web server (Nginx), SSH, firewall, backups | 2 | 2 GB | 30 GB |

Total RAM for the three VMs: about 9 GB, which leaves enough memory for the host.
Disks are not pre-allocated (thin provisioning).
Windows Server evaluation lasts 180 days and Windows 11 Enterprise evaluation lasts 90 days.

### 4. Network
- The default NAT network `VMnet8` is reused for this lab with subnet `192.168.50.0/24`. VMware Workstation allows only one NAT network, so a new NAT network cannot be created.
-  VMware's built-in DHCP is disabled on this network, because DC01 provides DHCP.
- Default gateway (VMware NAT): `192.168.50.2`. The host adapter `VMware Network Adapter VMnet8` uses `192.168.50.1`.
### 5. IP Plan
| Host | IP | Method |
|---|---|---|
| Gateway (VMware NAT) | 192.168.50.2 | Provided by VMware |
| DC01 | 192.168.50.10 | Static |
| LINUX01 | 192.168.50.20 | Static |
| Clients (CLIENT01 and others) | 192.168.50.100 – 192.168.50.150 | DHCP from DC01 |

DNS server for all machines: `192.168.50.10` (DC01).

### 6. Domain
- Domain name: `corp.local`
- Departments (Organizational Units) and 25 users will be created later with a PowerShell script from a CSV file.

### 7. Services and Where They Run
| Service | Runs on |
|---|---|
| Active Directory Domain Services | DC01 |
| DNS | DC01 |
| DHCP | DC01 |
| Group Policy | DC01 |
| File server (department shares) | DC01 |
| Nginx web server | LINUX01 |
| SSH and firewall (ufw) | LINUX01 |

### 8. Status
Design only. No virtual machine has been created yet. Progress, screenshots, scripts and problems with their fixes will be added to this repository as each phase is completed.

---

<div dir="rtl">

## العربية

### ١. الهدف
يحاكي هذا المختبر البنية التحتية لشركة صغيرة (نحو 25 مستخدماً في 3 أقسام) على جهاز محمول واحد باستخدام `VMware Workstation Pro`. بُني للتدرب على مهام إدارة الأنظمة الحقيقية وتوثيقها: `Active Directory` و`DNS` و`DHCP` و`Group Policy` وخادم الملفات وخادم ويب على `Linux` والنسخ الاحتياطي واستكشاف الأخطاء.

### ٢. الجهاز المضيف
| البند | القيمة |
|---|---|
| الجهاز | Lenovo IdeaPad 5 |
| المعالج | Intel Core i7-13620H |
| الذاكرة | 16 جيجابايت |
| التخزين | SSD بسعة 512 جيجابايت |
| برنامج المحاكاة | VMware Workstation Pro 25H2 |
| مجلد الأجهزة الافتراضية | `C:\VMs\corp-lab` |

### ٣. الأجهزة الافتراضية (مخطط لها)
| الجهاز | النظام | الدور | المعالجات | الذاكرة | القرص |
|---|---|---|---|---|---|
| DC01 | Windows Server 2022 Standard (واجهة رسومية) | متحكم النطاق: `AD DS` و`DNS` و`DHCP`، وخادم ملفات لاحقاً | 2 | 3 جيجابايت | 60 جيجابايت |
| CLIENT01 | Windows 11 Enterprise (نسخة تجريبية) | محطة عمل موظف منضمة إلى النطاق | 2 | 4 جيجابايت | 60 جيجابايت |
| LINUX01 | Ubuntu Server 26.04 LTS | خادم ويب داخلي (`Nginx`) و`SSH` وجدار ناري ونسخ احتياطي | 2 | 2 جيجابايت | 30 جيجابايت |

مجموع ذاكرة الأجهزة الثلاثة نحو 9 جيجابايت، فتبقى ذاكرة كافية للجهاز المضيف.
الأقراص غير محجوزة مسبقاً (تتوسع حسب الاستخدام).
مدة النسخة التجريبية من `Windows Server` هي 180 يوماً، ومن `Windows 11 Enterprise` هي 90 يوماً.

### ٤. الشبكة
- أُعيد استخدام شبكة `NAT` الافتراضية `VMnet8` لهذا المختبر بنطاق `192.168.50.0/24`. يسمح `VMware Workstation` بشبكة `NAT` واحدة فقط، فلا يمكن إنشاء شبكة `NAT` جديدة.- خدمة `DHCP` المدمجة في `VMware` معطلة على هذه الشبكة، لأن `DC01` هو من يوزع العناوين.
- بوابة الشبكة (`NAT` الخاص بـ `VMware`): `192.168.50.2`، ومحول الجهاز المضيف `VMware Network Adapter VMnet8` عنوانه `192.168.50.1`.
### ٥. خطة العناوين
| الجهاز | العنوان | الطريقة |
|---|---|---|
| البوابة (`NAT`) | 192.168.50.2 | يوفرها `VMware` |
| DC01 | 192.168.50.10 | ثابت |
| LINUX01 | 192.168.50.20 | ثابت |
| الأجهزة العميلة (`CLIENT01` وغيره) | من 192.168.50.100 إلى 192.168.50.150 | `DHCP` من `DC01` |

خادم `DNS` لكل الأجهزة: `192.168.50.10` (وهو `DC01`).

### ٦. النطاق
- اسم النطاق: `corp.local`
- ستُنشأ الأقسام (الوحدات التنظيمية) و25 مستخدماً لاحقاً بسكربت `PowerShell` من ملف `CSV`.

### ٧. الخدمات وأماكن تشغيلها
| الخدمة | تعمل على |
|---|---|
| Active Directory Domain Services | DC01 |
| DNS | DC01 |
| DHCP | DC01 |
| Group Policy | DC01 |
| خادم الملفات (مجلدات الأقسام) | DC01 |
| خادم الويب Nginx | LINUX01 |
| SSH والجدار الناري (ufw) | LINUX01 |

### ٨. الحالة
تصميم فقط. لم يُنشأ أي جهاز افتراضي بعد. ستضاف إلى هذا المستودع التقدمات ولقطات الشاشة والسكربتات والمشاكل وحلولها مع إكمال كل مرحلة.

</div>
