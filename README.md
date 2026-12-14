# VirtualBox Network Playbook for Kali Linux Labs

Plan your VM network, record a known working state, and diagnose connectivity without a blanket reset. This guide helps beginners distinguish **internet access**, **communication between lab VMs**, and **isolation from ordinary networks**.

## Choose the network for the task

| Mode | Useful for | Boundary to understand |
|---|---|---|
| NAT | A VM downloading updates through the host | Outbound access is available; separate default NAT adapters do not automatically form a shared lab network |
| NAT Network | Multiple VMs needing a shared network and outbound connectivity | Configure membership deliberately; outbound access remains possible |
| Internal Network | A deliberately isolated VM-to-VM exercise | VMs with the same network name can communicate; no default host or internet connection |
| Host-only | Host-to-VM and VM-to-VM work | The host participates, so this is not isolation from the host |
| Bridged | A VM intentionally joining a physical network | Exposes the VM to that network; unsuitable as a default for vulnerable practice targets |

A VM with multiple adapters can connect otherwise separate environments. Guest routing, forwarding, proxies and host configuration still matter. Network mode names are not a guarantee of complete isolation. For this repository family's first Kali course, a loopback-only training server avoids needing a vulnerable second VM.

## Before a session

1. Write down the goal, authorized targets and required connectivity.
2. Use a disposable VM for risky experiments. Take a named snapshot and record what it contains. A snapshot on the same disk is not an independent backup.
3. Record VirtualBox version, VM name, adapter mode, network name, cable state and port forwards.
4. Keep deliberately vulnerable targets on an internal lab network. Use a separate, controlled update process where needed.
5. Check shared folders, clipboard integration and drag-and-drop: enable only what your exercise needs.
6. Keep real credentials, work files and private project checkouts outside the training VM and public examples.

Do not disable managed VPNs or security controls as a routine setup step. Explain any network change and preserve the previous state.

## Capture a baseline inside Kali

```bash
ip -br address
ip route
nmcli device status
nmcli connection show --active
```

Use the interface names actually shown. NetworkManager commands apply only where NetworkManager manages the connection. Save private notes locally; network-state output may expose names and addresses. For an internet test, first confirm the host can browse, then use the focused [Kali connectivity guide](https://github.com/MH1983-web/-kali-network-recovery-example-).

## When a lab stops working

1. Stop the current exercise and describe the exact failure: DNS lookup, HTTPS, VM-to-VM connection, or local service.
2. Compare the current adapter settings, addresses and routes with the baseline.
3. Check that the intended service is running and listening on the expected address. A service bound to 127.0.0.1 is available only inside that VM.
4. Investigate the layer where evidence changed. A missing route and a missing DNS answer require different investigation.
5. Make one targeted change through the relevant manager, or revert the disposable VM to its known snapshot after preserving notes. A snapshot revert discards later VM state; check what you need to keep first.
6. Repeat the original test and verify that isolation and security controls still match the plan.

Avoid copying a “reset everything” script. Flushing firewall rules, deleting the main routing table or restarting networking can remove access and protections. A general playbook cannot determine which rules are required on your machine.

## Session close-out checklist

- Stop the training server, proxy or other processes you started.
- Revert only changes whose purpose and previous state you recorded.
- Confirm the intended network mode and any port forwards.
- Check the original service or connectivity test again.
- Keep evidence and learning notes; remove no unrelated files.
- Mark unresolved failures explicitly rather than claiming recovery.

This is a documentation playbook. It has not been automatically tested against every host OS, VirtualBox release or network layout, and it does not promise a sixty-second fix.

## Keep a useful incident note

`Date | VM / host versions | Intended layout | Symptom | Before evidence | One change | Retest | Isolation check | Remaining uncertainty`

Use fictional addresses in public reports. For practical commands with a reproducible target, start [Kali Linux Hands-on Labs](https://github.com/MH1983-web/kali-linux-hands-on-labs).

## Official references

- [Oracle VirtualBox manual — virtual networking](https://www.virtualbox.org/manual/ch06.html)
- [Oracle VirtualBox documentation](https://www.virtualbox.org/wiki/Documentation)
- [NetworkManager nmcli manual](https://networkmanager.dev/docs/api/latest/nmcli.html)
- [Kali virtualization documentation](https://www.kali.org/docs/virtualization/)


## Explore related public projects

Choose by the task you want to practise. Each project documents its own prerequisites, evidence and limitations.

| Project | What you can do |
|---|---|
| [Learn Kali tools](https://github.com/MH1983-web/kali-linux-hands-on-labs) | 18 tool guides, 8 local labs and repeatable checks |
| [Analyse saved security evidence](https://github.com/MH1983-web/aidid-security-research-toolkit) | Offline Python SOC analysis and synthetic practice |
| [Practise Linux recovery](https://github.com/MH1983-web/aidid-linux-recovery-verifier) | Selected-file recovery, rollback and scoped verification |
| [Learn AI training freelance work](https://github.com/MH1983-web/ai-training-freelance-starter-kit) | Annotation, response evaluation and an offline workbook |
| [Clean CSV files privately](https://github.com/MH1983-web/csv-rescue) | A free browser app that works locally |
| [Study post-quantum cryptography](https://github.com/MH1983-web/pqc-tls-learning-lab) | A roadmap and experiment design; no invented measurements |
| [Fix Kali VM connectivity](https://github.com/MH1983-web/-kali-network-recovery-example-) | A Windows-host and VirtualBox diagnosis guide |

Found this useful? Star or share the project, and open an issue if a beginner step is unclear. Include the exact step, expected result and actual result using fictional data. Never post credentials, customer material or private repository content.
