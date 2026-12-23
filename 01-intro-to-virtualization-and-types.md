# Virtualization (16 Dec)

## 1. Virtual vs Physical

| Physical | Virtual |
|---|---|
| Has a physical existence | Has no physical existence |
| You can touch it | It exists only through software |
| Example: a server, RAM stick, hard disk | Example: a virtual machine, virtual CPU, virtual disk |

## 2. What is Virtualization?
**Virtualization is a technology that uses software to create virtual versions of physical resources.**

In simple words, we take one real computer and use software to divide it into many "pretend" computers. Each one behaves like a separate, real computer.

Each of these is called a **Virtual Machine (VM)**, and each VM gets its own:
- Operating system (O.S)
- CPU share (vCPU)
- RAM
- Storage
- Network connection and IP address
- Applications or services

**Easy example:** think of a big building. Instead of one family using the whole building, we divide it into flats. Every family has its own space and door, but they all share the same land, water supply and electricity.

- Building = physical server
- Flats = virtual machines
- Building manager = hypervisor

### Important terms
- **Host:** the physical machine that provides the resources.
- **Guest:** a VM running on the host.
- **Guest OS:** the operating system installed inside a VM.
- **Hypervisor:** the software that creates and manages VMs.

## 3. How things worked in the 1990s
The usual rule was **1 server → 1 O.S → 1 service**.

If a company needed a web server, DHCP and DNS, it bought three separate machines.

| Machine | Runs | IP address | Cost |
|---|---|---|---|
| Server 1 | O.S + Web server | 192.168.1.4 | 1.5 Cr |
| Server 2 | O.S + DHCP | 192.168.1.5 | 1.5 Cr |
| Server 3 | O.S + DNS | 192.168.1.6 | 1.5 Cr |

**Total: 3 physical machines, about 4.5 Cr**

### What do these services do?
- **Web server:** sends web pages to users who open a website.
- **DHCP:** automatically gives IP addresses to devices on a network.
- **DNS:** changes a name like amazon.com into an IP address.

### Why one service per server?
- If one application crashed the system, the others stayed safe.
- Different applications could need different operating systems or settings.
- It was simpler to manage security and updates for one job.

The reasons made sense, but it wasted a lot of hardware.

## 4. The main problem: underutilized hardware
**Underutilized** means we have the resource but are not using most of it.

**Example: Amazon.com, 1999**

| Server | CPU used | RAM used |
|---|---|---|
| Web server (normal) | 2% | 30% |
| Web server (heavy load) | 80% | 85% |
| DHCP server | 3% | 20% |

A company had to buy servers big enough for the **busiest time**, but on normal days most of that power sat idle.

### What did this waste?
- **Money:** buying and maintaining extra machines
- **Electricity:** idle servers still use power
- **Cooling:** more machines produce more heat
- **Space:** more racks and bigger server rooms
- **Time:** more hardware to set up and repair

## 5. The solution: Virtualization (2000s)
Instead of many physical machines, we use **1 physical machine** to run **many virtual machines**.

```
+-----------------------------------------+
|   VM 1     VM 2     VM 3     VM 4       |
|   Web      DHCP     DNS      File/FTP   |
|   +OS      +OS      +OS      +OS        |
+-----------------------------------------+
|              HYPERVISOR                 |
+-----------------------------------------+
|   PHYSICAL SERVER (CPU, RAM, Storage)   |
+-----------------------------------------+
```

In our example, this server has IP 192.168.1.4 and costs about 2.5 Cr, compared with 4.5 Cr for three separate machines.

### Sharing the resources

| | RAM | CPU | Storage |
|---|---|---|---|
| **Physical server** | 64 GB | 24 CPUs | 4 TB SSD |
| **VM 1** | 4 GB | 2 vCPU | 30 GB |
| **VM 2** | 8 GB | 4 vCPU | 50 GB |

After VM 1 and VM 2, the server still has about **52 GB RAM** free for more VMs (ignoring what the hypervisor itself uses).

### Before and after

| | Without virtualization ❌ | With virtualization ✅ |
|---|---|---|
| Setup | 1 server, 1 O.S, 1 service | 1 server, 10 VMs, 10 services |
| CPU idle | 98% | 8% |
| RAM free | 80% | 5% |

**Note:** in real life, we usually keep some spare capacity for sudden load and failures, so servers are not filled completely.

## 6. Hypervisor
A **hypervisor** is virtualization software that gives a machine the ability to create and run VMs.

It:
1. Creates, starts, stops and deletes VMs
2. Gives each VM its share of CPU, RAM and storage
3. Keeps VMs separate from each other
4. Controls how VMs use the physical hardware

### Types of hypervisors

| | Type 1 (Bare metal) | Type 2 (Hosted) |
|---|---|---|
| Installed on | Directly on hardware | On top of a normal O.S |
| Speed | Faster | Usually slower |
| Used for | Servers, data centres | Learning, testing on laptops |
| Examples | VMware ESXi, Microsoft Hyper-V, Xen | VirtualBox, VMware Workstation |

```
Type 1:  Hardware → Hypervisor → VMs
Type 2:  Hardware → O.S → Hypervisor → VMs
```

## 7. Portability and speed
**Portability** means a VM can be moved easily, because it is stored mainly as files.

- **VM creation:** about 10 minutes
- **VM cloning:** about 2 seconds in our example (the actual time depends on size and method)

Compare this with a physical server, which can take days or weeks to order, deliver and set up.

### Useful VM features
- **Cloning:** making a copy of a VM
- **Snapshot:** saving the current state, so we can go back if something breaks
- **Template:** a ready-made VM used to create new ones quickly
- **Migration:** moving a VM to another physical server, sometimes while it is still running

## 8. Other types of virtualization
- **Server:** many virtual servers on one physical server
- **Desktop:** using a desktop that actually runs on a remote machine
- **Storage:** combining many disks so they appear as one pool
- **Network:** creating virtual networks, switches and routers in software
- **Application:** running an app without installing it in the normal way

## 9. Advantages and disadvantages

**Advantages**
- Lower hardware, electricity and cooling costs
- Better use of resources
- Fast creation and cloning
- Easier backup and recovery
- Safe place for testing
- VMs are isolated from each other

**Disadvantages**
- If the physical server fails, all its VMs can go down
- Too many VMs on one machine can make them slow
- Needs skilled people to manage it
- Software licences can be costly

## 10. History
- **1960s:** IBM used virtualization on large mainframe computers.
- **1998:** VMware was founded.
- **1999:** VMware Workstation brought virtualization to ordinary PCs.
- **2001:** VMware released the **ESX Server** hypervisor.
- **2003 onwards:** other hypervisors such as Xen, KVM and Hyper-V appeared.

## 11. Virtualization and Cloud Computing
Cloud platforms like AWS, Microsoft Azure and Google Cloud rely heavily on virtualization. When you rent a "server" on the cloud, you usually get a VM running on their physical hardware.

## 12. Quick revision
- **Virtualization:** using software to create virtual versions of physical resources
- **VM:** a software-based computer
- **Hypervisor:** creates and manages VMs
- **Host / Guest:** physical machine / VM
- **Main problem solved:** underutilized hardware
- **Old model:** 1 server → 1 O.S → 1 service
- **New model:** 1 server → many VMs → many services

## Practice questions
1. What is virtualization? Explain with an example.
2. Why was hardware underutilized in the 1990s?
3. What is the role of a hypervisor?
4. Differentiate between Type 1 and Type 2 hypervisors.
5. Write any four advantages of virtualization.