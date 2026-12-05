---
sidebar_position: 4
---

# Migrate a VMware VM to OpenShift Virtualization with MTV

In this lab you cold-migrate a powered-off VMware VM to Red Hat OpenShift Virtualization on IBM Cloud (ROVS) using the Migration Toolkit for Virtualization.

## Overview and purpose
The **Migration Toolkit for Virtualization (MTV)** orchestrates the discovery, conversion, resource mapping, and execution needed to migrate virtual machines from VMware vSphere to ROVS at scale.

In a **cold migration** the source VMware VM is powered off, so no data changes while MTV:
1. Connects securely to the VMware vCenter provider across the IBM Cloud Transit Gateway.
2. Converts the VM disk format from **VMDK** to native KubeVirt container disks via `virt-v2v` and injects required VirtIO drivers.
3. Translates source VMware network port groups and datastores to OpenShift Localnet CUDNs and OpenShift Data Foundation (ODF / Ceph) storage classes.
4. Generates declarative `VirtualMachine` Custom Resources in OpenShift and launches the migrated workload.

---

## Before you begin

- A lab number, which replaces `<your lab number>` in every name in the steps.
- Access to the OpenShift web console of the lab cluster, with your lab project `lab-4399-ph-lab-<your lab number>`.
- A powered-off source VM in the **lab-4399** folder of the vCenter provider `ocp-gym-vc`. This is your lab VM.
- The Migration Toolkit for Virtualization operator, already installed on the cluster. The console menu shows **Migration for Virtualization** when it is.

Time to complete: 25 minutes.

## Terms used in this lab

- **MTV (Migration Toolkit for Virtualization)**: the operator that moves VMs from VMware to OpenShift Virtualization. It is based on the upstream Konveyor Forklift project.
- **ROVS**: Red Hat OpenShift Virtualization Service on IBM Cloud, the migration target.
- **VMDK**: the VMware virtual disk file format.
- **`virt-v2v`**: the tool MTV runs to convert guest drivers, partitions and disk formats to KubeVirt-native formats.
- **VirtIO drivers**: drivers that let a guest operating system use KVM virtual devices.
- **CUDN (ClusterUserDefinedNetwork)**: an OpenShift cluster-wide network definition. A **Localnet** CUDN attaches VMs to a physical VLAN.
- **ODF (OpenShift Data Foundation)**: the storage layer, backed by Ceph, that provides the target storage class.
- **Network map**: an MTV rule that routes each source VM network to a target OpenShift network.
- **Storage map**: an MTV rule that connects each source VMware datastore to a target Kubernetes `StorageClass`.
- **Provider**: a source or target platform that MTV connects to. `ocp-gym-vc` is the source vCenter and `host` is the local OpenShift cluster.

---

## Learning Objectives
By completing this lab, you will be able to:
- **Configure Network Maps** to bind VMware NSX overlay segments to OpenShift Localnet CUDNs.
- **Configure Storage Maps** to redirect VMware datastores to OpenShift Data Foundation (`ocs-storagecluster-ceph-rpd`) storage classes.
- **Build and Execute** a declarative Cold Migration Plan within MTV.
- **Monitor the Migration Pipeline** from disk transfer through post-migration VM boot.

---

## Architecture & Data Flow Diagram

The first diagram illustrates the end-to-end migration topology connecting VMware Cloud Foundation (VCF) on Classic Infrastructure to OpenShift Virtualization on IBM Cloud VPC:

![MTV Migration Architecture](/img/lab/arch-migrate-mtv.png)

### Target Network Architecture for Migrated Workloads

Once migrated, the workload attaches to the shared **Localnet CUDN** (`lab-common` / VLAN 500) on the dedicated VPC Subnet for migrated VMs (`10.26.6.0/24`):

![Target Network Architecture for Migrated VMs](/img/lab/arch-migrate-target-net.png)

---

## Hands-On Steps

### Step 1 – Create a Network Map

**a.** In the OpenShift web console left navigation menu, click **Migration for Virtualization** → **Network maps**.

![Migration for Virtualization → Network maps](/img/lab/image93.png)

**b.** Click **Create network map** → **Create with form**.

![Create network map – Create with form](/img/lab/image95.png)

**c.** Fill out the Network Map form:

| Field | Value |
| :--- | :--- |
| Network map name | `<your lab number>-networkmap` (e.g. `lab1-networkmap`) |
| Project | Select YOUR project (`lab-4399-ph-lab-<your lab number>`) |
| Source provider | `ocp-gym-vc` |
| Target provider | `host` |
| Source network | `6a7c55c9e78638eb8066f39-segment` |
| Target network | `lab-4399-ph-lab-<your lab number>/lab-4399-ph-lab-<your lab number>` |

**d.** Click **Create**.

---

### Step 2 – Create a Storage Map

**a.** In the left navigation menu, click **Migration for Virtualization** → **Storage maps**.

![Create storage map – Create with form](/img/lab/image100.png)

**b.** Click **Create storage map** → **Create with form**.

**c.** Fill out the Storage Map form:

| Field | Value |
| :--- | :--- |
| Storage map name | `<your lab number>-storagemap` (e.g. `lab1-storagemap`) |
| Project | Select YOUR project (`lab-4399-ph-lab-<your lab number>`) |
| Source provider | `ocp-gym-vc` |
| Target provider | `host` |
| Source storage | `6a7c55c9e78638eb8066f39-storage` |
| Target storage | `ocs-storagecluster-ceph-rpd` |

**d.** Click **Create**.

---

### Step 3 – Access Migration Plans

**a.** In the left navigation menu, click **Migration for Virtualization** → **Migration plans**.

![Migration for Virtualization → Migration plans](/img/lab/image104.png)

**b.** Click **Create Plan**.

---

### Step 4 – Configure General Settings

In the **General** tab, fill in the following details:

| Field | Value |
| :--- | :--- |
| Plan name | `cold-migration-lab<your lab number>` (e.g. `cold-migration-lab1`) |
| Plan project | Select YOUR project (`lab-4399-ph-lab-<your lab number>`) |
| Source provider | `ocp-gym-vc` |
| Target provider | `host` |
| Target project | Select YOUR project (`lab-4399-ph-lab-<your lab number>`) |

![Migration plan general settings](/img/lab/image106.png)

Click **Next**.

---

### Step 5 – Select Your Source VM

**a.** Expand the **lab-4399** folder in the source VM inventory tree.

**b.** Select the checkbox next to **YOUR** lab VM.

![VM selection with lab-4399 dropdown expanded](/img/lab/image108.png)

**c.** Click **Next**.

---

### Step 6 – Assign the Network Map

**a.** Confirm **"Use an existing network map"** is selected.

**b.** Select the network map you created in Step 1 from the dropdown (e.g. `lab<your lab number>-networkmap`).

![Network map dropdown selection](/img/lab/image109.png)

**c.** Click **Next**.

---

### Step 7 – Assign the Storage Map

**a.** Confirm **"Use an existing storage map"** is selected.

**b.** Select the storage map you created in Step 2 from the dropdown (e.g. `lab<your lab number>-storagemap`).

![Storage map dropdown selection](/img/lab/image110.png)

**c.** Click **Next**.

---

### Step 8 – Select Cold Migration Type

**a.** Select **Cold migration** as the migration type.

![Cold migration type selected](/img/lab/image111.png)

**b.** Click **Skip to review**.

---

### Step 9 – Review and Create the Plan

**a.** Review your configuration summary.

**b.** Click **Create plan**.

---

### Step 10 – Start the Migration

**a.** On the **Migration plans** list, click the name of your migration plan (note the migration plan may already be open).

**b.** Click **Start**. The cold migration of your source VM will now begin.

---

### Step 11 – Monitor Migration Progress

**a.** Click on the **Virtual machines** and click on the twisty to view execution progress:
- Volume creation on ODF Ceph storage.
- Disk transfer and `virt-v2v` conversion.
- Guest VM launch in OpenShift.

![Create plan button](/img/lab/cold-migration-progress.png)

**b.** Wait for the status to reach **Completed**. This may take 5-10 minutes.

---

🎉 **Congratulations, you have completed Lab 3! You have successfully migrated an enterprise VMware virtual machine to OpenShift Virtualization using MTV.**
