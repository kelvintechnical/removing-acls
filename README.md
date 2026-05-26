# Lab: Removing ACLs — `setfacl -x`, `setfacl -b`, and `setfacl -k`

- **Series:** linux-ops-mastery — RHCSA Permissions, Special Bits & ACLs
- **Subjects covered:** Removing a single named row (`-x`), wiping all extended ACL (`-b`), stripping **default** rows only (`-k`), when `chmod` removes ACL `+` (legacy gotcha), verifying removal with `getfacl` and `ls -l`, safe teardown order on busy directories
- **Career arcs covered:** RHCSA (return file to "simple" perms), RHCE (`state: absent` + cleanup tasks), SRE (rollback ACL change), DevOps (idempotent reset scripts), AI/MLOps (dataset ACL rollback after experiment)
- **Prerequisite:** Labs 48–51 (you can create rows to delete)
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 build busy ACL · 2–3 `-x` single row · 4–5 `-k` defaults only · 6 `-b` nuclear + cleanup

---

## Objective

Grants are easy; **clean exits** separate professionals from people who leave landmines. `setfacl` ships three removal verbs you must not confuse: **`-x`** removes one matching entry, **`-k`** removes **default ACL only** (leaving access ACL intact), **`-b`** removes **every extended ACL entry** on the object (returning it to minimal/classic ACL state). By the end of this lab you pick the verb that matches the ticket — "remove Alice" vs "strip defaults" vs "make this file boring again."

The capstone is a single directory that had access + default rows; you demonstrate all three removal modes in a documented order, then delete the tree.

> **Lab safety note:** `/root/remove-acl-lab`. On production trees, run `getfacl -Rp` backup **before** `-b`.

---

## Concept: `-x` Is Surgical, `-k` Is Default-Only, `-b` Is Reset

```
   Extended ACL present: ls shows trailing '+'

   -x u:alice      remove one named user row
   -k              strip default ACL rows on a directory
   -b              strip ALL extended ACL rows (access + default)

   After -b on a file: '+' usually disappears — back to chmod-only world
```

> **Why this matters:** Running `-b` when the ticket asked to remove only defaults (`-k`) destroys access rows you still needed.

---

## 📜 Why Removal Commands Matter — The Story

ACLs spread organically during incidents ("just setfacl for the vendor"). Months later nobody knows why `+` exists. Removal tools became first-class because **auditors** and **filesystem migrations** require returning objects to a known baseline without deleting data.

> **The point of the story:** Removal is not "less important" than grants — it is how you close tickets.

---

## 👪 The Removal Verb Family — Who Lives There

| Flag | Target | Typical use |
|---|---|---|
| `-x entry` | One row (e.g. `u:alice`, `g:devs`) | Offboarding one principal |
| `-k` | Default ACL on directory | Stop inheritance only |
| `-b` | Entire extended ACL | Nuclear reset |

### Related

| Tool | Role |
|---|---|
| `getfacl` | Before/after evidence |
| `chmod` | After `-b`, tune base bits |

> **The point of the family tree:** Match verb width to ticket width.

---

## 🔬 The Anatomy of `setfacl -x u:alice FILE` — In One Diagram

```
$ setfacl -x u:alice report.txt
           │   │     └── inode
           │   └─ entry selector: user alice (named)
           └─ remove matching entry

If entry missing: non-zero exit status (check $? in scripts)
```

> **Reading rule:** `-x` takes the same `u:name` / `g:name` / `m::` selectors as `-m`.

---

## 📚 Removal Reference Table

| Task | Command |
|---|---|
| Drop user row | `setfacl -x u:bob f` |
| Drop group row | `setfacl -x g:devs f` |
| Drop defaults only | `setfacl -k dir` |
| Wipe all ACL entries | `setfacl -b path` |
| Reset file to chmod only | `setfacl -b f && chmod 644 f` |

> **Rule one of removal:** Capture `getfacl -Rp` **before** `-b`.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | "Remove ACL" tasks test verb precision. |
| **RHCE candidate** | Ansible `state: absent` per entry vs wipe role. |
| **SRE / Platform** | Rollback path in change windows. |
| **DevOps** | Terraform null_resource cleanup hooks. |
| **AI / MLOps** | Experiment ended — return volume to baseline ACL. |

---

## 🔧 The 6 Tasks

---

### Task 1 — Construct a busy directory (access + defaults)

**Purpose:** Something worth dismantling.

```bash
sudo -i
mkdir -p /root/remove-acl-lab/tree
cd /root/remove-acl-lab
id alice &>/dev/null || useradd alice
echo body > tree/file.txt
setfacl -m u:alice:rwx tree
setfacl -m u:alice:rwx tree/file.txt
setfacl -d -m u:alice:rwx tree
setfacl -d -m m::rwx tree
getfacl tree | sed -n '1,40p'
```

**Human-Readable Breakdown:** Directory has access rows + default rows; file has named user.

**Expected output:**

```text
default:user:alice:rwx
default:mask::rwx
...
```

**Switches**

| Token | Meaning |
|---|---|
| `-d -m` | default rows |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| invalid | defaults need directory |

---

### Task 2 — Remove only Alice from the file (`-x`)

**Purpose:** Surgical strike on file.

```bash
setfacl -x u:alice tree/file.txt
getfacl tree/file.txt
ls -l tree/file.txt
```

**Human-Readable Breakdown:** Named user row vanishes; `+` may disappear if no other extended rows.

**Expected output:**

```text
user::rw-
group::r--
other::r--
```

**Switches**

| Token | Meaning |
|---|---|
| `-x u:alice` | remove that entry |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Operation unsupported | Lab 47 |

---

### Task 3 — Remove a group row if you add one (optional duplicate)

**Purpose:** Practice `-x` on `g:` entries.

```bash
getent group devs >/dev/null || groupadd devs
setfacl -m g:devs:r-- tree/file.txt
setfacl -x g:devs tree/file.txt
getfacl tree/file.txt
```

**Human-Readable Breakdown:** Add then remove `group:devs:` row.

**Expected output:**

```text
(no group:devs: line)
```

**Switches**

| Token | Meaning |
|---|---|
| `-x g:devs` | remove named group entry |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| invalid argument | typo in group name |

---

### Task 4 — Strip **defaults only** with `-k` on directory

**Purpose:** Keep access ACL on `tree/` but remove inheritance blueprint.

```bash
getfacl tree | grep default
setfacl -k tree
getfacl tree | grep default || echo "defaults gone"
```

**Human-Readable Breakdown:** `-k` deletes default ACL lines; access rows like `user:alice:rwx` on directory may remain.

**Expected output:**

```text
defaults gone
```

**Switches**

| Token | Meaning |
|---|---|
| `-k` | remove default ACL |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Invalid argument` | Target is not directory with defaults |

---

### Task 5 — Nuclear `setfacl -b` on directory

**Purpose:** Remove remaining extended ACL entirely.

```bash
setfacl -b tree
ls -ld tree
getfacl tree
```

**Human-Readable Breakdown:** `+` should disappear from mode if no extended ACL remains.

**Expected output:**

```text
drwxr-xr-x ... tree
```

**Switches**

| Token | Meaning |
|---|---|
| `-b` | remove all extended ACL entries |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| still shows `+` | extended attributes unrelated? rare — recheck getfacl |

---

### Task 6 — Capstone: scripted snapshot + rollback story + cleanup

**Purpose:** Show disciplined workflow.

```bash
getfacl -Rp /root/remove-acl-lab > /root/remove-acl-lab/BEFORE.txt
setfacl -R -b /root/remove-acl-lab/tree
find /root/remove-acl-lab/tree -exec ls -ld {} \;
```

**Cleanup**

```bash
rm -rf /root/remove-acl-lab
userdel -r alice 2>/dev/null || true
groupdel devs 2>/dev/null || true
exit
```

**Human-Readable Breakdown:** Recursive `-b` wipes children — **dangerous** outside lab; here intentional.

**Expected output:**

```text
(no '+' in ls lines after wipe)
```

**Switches**

| Token | Meaning |
|---|---|
| `-R` with setfacl | recurse (GNU setfacl) |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| partial wipe | rerun with `-R` from top |

---

## 🔍 Removal Decision Guide

```
What to remove?
  │
  ├── One vendor user row
  │     └── setfacl -x u:vendor1 file
  │
  ├── Stop future inheritance only
  │     └── setfacl -k directory
  │
  ├── Return object to chmod-only simplicity
  │     └── setfacl -b path && chmod ...
  │
  └── Entire subtree back to baseline
        └── getfacl backup first, then setfacl -R -b topdir
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Busy dir: access + defaults + file ACL
- [ ] 02 `-x u:alice` on file
- [ ] 03 optional `-x g:devs`
- [ ] 04 `-k` strip defaults on dir
- [ ] 05 `-b` on dir, verify `+` gone
- [ ] 06 snapshot story, recursive `-b`, cleanup

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Used `-b` when `-k` wanted | lost access rows | restore from backup |
| Forgot `-R` | children still have ACL | recurse |
| Assumed `-x` resets mode bits | chmod unchanged | adjust chmod separately |
| No backup before `-b -R` | career-limiting | `getfacl -Rp` first |
| Confused `-k` with chmod | nonsense | read man setfacl |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Memorize the three-flag story: **x single, k defaults, b all**.

**RHCE candidate**
- Map each flag to Ansible `posix_acl` parameters.

**SRE / Platform interview**
- Narrate backup-before-nuclear discipline.

**DevOps**
- Never auto-run `-b -R` in production without MR approval.

**AI / MLOps**
- Post-experiment ACL reset is part of cost control.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 49 — Modifying ACLs | creates rows |
| Lab 51 — Default ACLs | creates defaults to `-k` |
| Lab 54 — NFSv4 ACLs | different removal tools |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
