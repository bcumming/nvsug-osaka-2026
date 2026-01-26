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

# What is Alps

Big ol' Cray EX system

* Installed in phases
* Partitioned for different communities - key part of new architecture

---

# History Lesson

Timeline for installation of Alps

* procurement
* installation
* start LLM training runs
* finish training runs

---

# Stay up to date: system software

GH200 introduced novel hardware features: Cache-coherent host-device memory spaces and ARM HPC CPU.

NVIDIA are iterating quickly on hardware and software

*The Linux kernel and GPU drivers need to be recent and updated regularly*

---

# Stay up to date: software stacks

Software stacks are complex and update frequently:
- AI software frameworks and models are evolving & releasing quickly
- AI users lean on models and data sets much more heavily
    - users will want to run models created yesterday... and two years ago

The old approach of "build a new version of X every year" doesn't scale:

- stacks too complicated for staff to maintain and update frequently
- ... while maintaining backward compatibility

*Containers are your friend*: NVIDIA release containers, use them and work with them

- you don't have the resources to maintain them yourself
- NVIDIA do - use their containers

CE integrates with SLURM, supports parallel file systems, and allows us to maintain network stack compatibility.

- Container engine handles hardware compatibility + ease of use + slurm

---

# Customer relations

The AI community were not familiar with using HPC systems:
- batch schedulers
- parallel file systems
- resource management

And we were not familiar with their needs...

consequences:
- small lacks of knowledge led to large delays and outages
- CSCS was not involved in development of code - problems went straight into production at scale

Solution
- Weekly interaction with enginners on each side
- 

Work closely with engineer-engineer interactions

---

# Fight fires

One day GPUs might be as reliable as CPUs, but that day won't be soon.

Failure rates are high and getting higher - it isn't your fault.

- Hardware failures and softare bugs in kernel and drivers will break runs constantly

Migigate and work around:

- develop early warning systems that can be extended to catch new failure modes
- develop protocols for removing, fixing/replacing, validating then redeploying bad nodes

And communicate clearly with users what to expect

- work with users on checkpointing: load and save have to be fast

---

# LLM training throughput one month apart

<img src="./images/before-after.png" class="h-100" align="center" alt="Alt text for the image">

---

# LLM training progress on 512 nodes

Over time:
- restarts less frequent
- interruptions less frequent
- progress constant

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
