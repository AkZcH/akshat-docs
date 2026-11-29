To follow the guide as written, you'd need roughly the level of someone who has run production Linux systems for a year or so. From what you describe (commands, a bit of Docker and Kubernetes, basic networking and OS), you're not there yet, and that's normal for an intern. You'd get stuck in the first section, because it assumes you can already reason about processes, memory, file descriptors and TCP. You need a "Phase 0" of roughly 6 to 8 weeks first, at 1.5 to 2 hours a day. That pushes the whole plan to about 4 months.

Your coding side isn't the gap. LeetCode and project experience cover the algorithms prerequisites. The gap is infrastructure fundamentals.

## What to know first, in priority order

**1. Linux and operating systems (most important)**

- **Bar:** explain fork/exec, virtual memory, the page cache, file descriptors, inodes, signals and permissions without notes. Use `ps`, `top`, `ss`, `lsof`, `strace`, `journalctl` and `df -i` comfortably.
- MIT Missing Semester: https://missing.csail.mit.edu/
- Linux Journey: https://linuxjourney.com/
- OSTEP, the virtualization and concurrency sections first: https://pages.cs.wisc.edu/~remzi/OSTEP/
- Julia Evans zines: https://wizardzines.com/

**2. Networking**

- **Bar:** explain what happens when you type a URL into a browser. That covers DNS, the TCP handshake, TLS and HTTP. Also know IPs, subnets and CIDR, ports, NAT, and the difference between L4 and L7 load balancing.
- Cloudflare Learning Center: https://www.cloudflare.com/learning/
- High Performance Browser Networking: https://hpbn.co/
- Kurose and Ross video lectures: search "Computer Networking Top-Down Approach lectures"

**3. Containers and Kubernetes fundamentals**

- **Bar:** write a Deployment and a Service YAML from scratch. Debug a CrashLoopBackOff and a Pending pod using `describe`, events and logs. Know what a container actually is (namespaces and cgroups, not a VM).
- Docker get-started: https://docs.docker.com/get-started/
- Kubernetes basics tutorial: https://kubernetes.io/docs/tutorials/kubernetes-basics/

**4. Cloud basics (AWS is the safest pick)**

- **Bar:** explain VPCs, subnets, route tables, security groups, IAM roles vs users, and what S3, EC2 and load balancers do.
- AWS Skill Builder free cloud fundamentals courses: search "AWS Skill Builder Cloud Practitioner"
- AWS docs, getting started: https://docs.aws.amazon.com/

**5. Databases**

- **Bar:** explain indexes (and why a query ignores them), ACID, transaction isolation levels, and primary-replica replication.
- Use the Index, Luke: https://use-the-index-luke.com/
- CMU 15-445 lectures: https://15445.courses.cs.cmu.edu/

**6. DevOps tooling basics**

- **Bar:** know Git beyond the basics (rebase, bisect). Write a GitHub Actions pipeline, a small Terraform config, and a Bash script that parses logs.

**7. Basic observability**

- **Bar:** run Prometheus and Grafana once, and write a simple query.

## What you don't need yet

The guide teaches these as it goes, so don't front-load them:

- Raft and consensus
- eBPF and service meshes
- BGP and BFD
- ArgoCD and Argo Rollouts
- Terraform state internals
- GPU and CUDA topics, unless you're going down the AI infra track

## Quick readiness check

Try answering these out loud in about two minutes each, with no notes:

1. What happens when you type a URL and press Enter?
2. What is the difference between a process and a thread?
3. A disk shows 100% full but you can't find large files. What are the possible causes?
4. What does a Kubernetes Service do, and how does traffic reach a pod?
5. What is an index, and when does it not help?
6. What is a subnet, and what do route tables and security groups do?
7. Why does a container not need a full OS?
8. What does `kill -9` do differently from `kill -15`?

If you can answer 6 or more solidly, start the SRE guide at week 1. If not, do Phase 0 first, in this order: Linux and OS, then networking, then Kubernetes and containers, then cloud.

## Use your internship as the study lab

You have a server and a supportive manager, which most candidates lack. For each topic above, break something on purpose and fix it, and ask your team for real tickets in that area. That sticks far better than reading, and it produces interview stories.

If your interview timeline is shorter than 4 months, tell me the date and I'll cut the plan down to what matters most. I can also write the Phase 0 plan as a week-by-week file if you want it.