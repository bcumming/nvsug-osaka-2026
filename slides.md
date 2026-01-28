---
theme: ./slidev-theme-cscs
---

# Looking back on training Apertus on Alps

## ... what we wish we had known

<br>

Ben Cumming

bcumming.github.io/nvsug-osaka-2026

How to keep up with AI's rapid transformation?: NVSUG BoF @ HPC Asia

---
layout: two-cols
layoutClass: gap-2
---

# Alps

Alps is a HPE Cray EX system with ~4000 nodes:

* **H2 2020**: Decision to use NVIDIA Grace-Hopper (GH200)
* **Q3 2023**: Cabinets installed
* **H1 2024**: GH200 blades delivered and tested
* **July 2024**: System was acceptance

Use case-specific and tenant-specific clusters:

* The priorit of AI changed 2020-2024;
* The ML PLatform was a key platform in July 2024;
* Training "Apertus" was the first major campain the GH200 nodes.

<br>

::right::

<br>

**CSCS had to integrate new hardware and a new community at the same time.**

<br>

<div class="flex justify-center">
    <img src="./images/alps-blah.png" class="h-60" alt="alps on the floor">
</div>

---
layout: two-cols-header
layoutClass: gap-2
---

# Stay up to date: system software

**The Linux kernel and GPU drivers need to be up to date**:
HPC system vendors are conservative with Linux and driver versioning and updates.
SLES 15.5 uses a 3 year old kernel and provides NVIDIA driver over 1 year old.

::left::

**GH200 introduced novel hardware features**:

- Cache-coherent host-device memory;
- ARM HPC CPU;
- GPU and CPU share the same power envelope.

**NVIDIA are iterating quickly on hardware and software**

- Drivers and libraries are not 100% cooked on release;
- NVIDIA proactively helped identify issues.

::right::


Key issues we faced:

- Memory pages stuck in HBM at the end of jobs:
    - upgrade to 570 driver
    - upgrade to latest grddrv 2.4.4
- Fixed in 565 driver:
    - NCCL performance variability
    - CPU draws power from GPU
- Fixed 2 years prior in the kernel:
    - kernel panics cause 2 hour MTBF for 512 node training runs

---
layout: two-cols-header
layoutClass: gap-2
---

# Stay up to date: you don't own the software stack

**ML software stacks are complex**: Frameworks and models evolve and releasing quickly.

::left::

Users use more third-party models and data sets
- Want to run models created yesterday... and two years ago.

Traditional "install  a new version of X every year and support for system lifetime" doesn't scale:

- Stacks are too complicated for staff to maintain and update frequently;
- ... while maintaining backward compatibility.

::right::

**Containers are your friend**: NVIDIA release ML containers on NGC:

- CSCS has limited staff to maintain software stacks;
- Containers isolate old and new environments, maintaining backwards compatibility for longer.

**Use a HPC container runtime**: CSCS provide our own "container engine":

- First class, transparent, container integration;
- SLURM and parallel file system support;
- CSCS focus resources on hooks for network, NCCL and GPU driver support.

---
layout: two-cols-header
layoutClass: gap-2
---

# The AI research community is relatively new to HPC

The communities using HPC at scale have developed deep HPC knowledge and relationships with centers.

::left::

AI researches were not familiar with using HPC systems:

- batch schedulers;
- parallel file systems.

And we were not familiar with their needs:

- Software version churn;
- NCCL tuning and best practices;
- AI software best practies (e.g. tuning PyTorch).
- Data sets.

::right::

Significant time and resources were lost because of this "cold start"

- small lacks of knowledge led to large delays and outages
- inefficient implementations went straight into production at scale

**Develop close engineer-enginner interactions between community and staff**

- Weekly interactions with enginners on each side;
- Help community to share on GitHub;

Avoid fire fighting and focus on developing common solutions.

---

# Accept and learn from failure (of GPUs)

One day GPUs might be as reliable as CPUs, but that day won't be soon.
- hardware failures and driver bugs will break runs constantly.

The system before Alps (Piz Daint) was very stable after 10 years of service.

**Accept that there will be failures after the initial "breaking in" period:**

- develop early warning systems that can be extended to catch new failure modes;
- develop protocols for removing, fixing/replacing, validating then redeploying bad nodes;

**Communicate clearly with users about the reality of reliability at scale**

- we had to help them tune their checkpointing for Lustre file systems.
- in the future we will need to look at industry best practices for automated job restarting.

---

# LLM training throughput one month apart

<img src="./images/before-after.png" class="h-100" align="center" alt="Alt text for the image">

---

# LLM training progress on 512 nodes

<img src="./images/llm-progress.png" class="h-70" alt="Alt text for the image">

---

<br>
<br>
<br>
<br>
<br>
<br>
<br>

## Thank you
## ... and good luck

<br>
<br>

---
layout: two-cols
layoutClass: gap-2
---

# Example two columns

Installed software is part of your environment.

Linux/Unix best practice is to use **prefix-based installation**

`make install` of SQLite3 configured with `--prefix=$SQLITE_ROOT` generates the following:
```
$SQLITE_PATH/bin/sqlite3
$SQLITE_PATH/include/sqlite3.h
$SQLITE_PATH/lib/libsqlite3.so
$SQLITE_PATH/lib/libsqlite3.a
$SQLITE_PATH/lib/pkgconfig/sqlite3.pc
```

**modify, add or delete a path, and runtime behavior can change.**

::right::

hello world
---

<img src="./images/edf.png" class="h-100" alt="Alt text for the image">

---
