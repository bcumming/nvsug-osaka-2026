---
theme: ./slidev-theme-cscs
---

# Looking back on training Apertus on Alps

## ... what we wish we had known

<br>

Ben Cumming

bcumming.github.io/nvsug-osaka-2026

NVSUG BoF @ HPC Asia

---

<img src="./images/edf.png" class="h-100" alt="Alt text for the image">

---

<img src="./images/before-after.png" class="h-120" alt="Alt text for the image">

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

# Keep it up to date

New kernel and driver are required for new hardware

---

# Customer relations

Work closely with engineer-engineer interactions

---

# Containerise

Software stacks are complex and update frequently

- you don't have the resources to maintain them yourself
- NVIDIA do - use their containers
- Container engine handles hardware compatibility + ease of use + slurm

---

# Fight fires

Failure rates are high -- it isn't your fault

- work with customers on checkpointing: load and save have to be fast
- 

---

# Keep it new

Keep 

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
