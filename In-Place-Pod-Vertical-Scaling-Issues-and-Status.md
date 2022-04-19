# Objective

Track the latest state and action items for [In-Place Pod Vertical Scaling](https://github.com/kubernetes/kubernetes/pull/102884/) feature

## Release Milestone Targets

| Stage | Milestone |
|-------|-----------|
| Alpha | v1.25     |
| Beta  | v1.26     |
| GA    | v1.28     |
---------------------

## Alpha Blocker Issues

| Issue #                                         | Description                    | Owner           | PR      | Status                      |
|-------------------------------------------------|--------------------------------|-----------------|---------|-----------------------------|
| [#9043](/kubernetes/kubernetes/issues/9043)     | In-place Pod Update feature    | @vinaykul       | [#102884](kubernetes/kubernetes/pull/102884) | PR approved by SIG-API (Tim Hockin). Awaiting SIG-sched (@Huang-Wei) & SIG-node (Derek) review and approvals |

## Beta Blocker Issues
| Issue #                                         | Description                    | Owner           | PR      | Status                      |
|-------------------------------------------------|--------------------------------|-----------------|---------|-----------------------------|
| [#107911](/kubernetes/kubernetes/issues/107911) | Add CRI support to containerd  | @ruiwen-zhao    | [#6517](containerd/containerd/pull/6517) | Draft PR ready. Awaiting PR 102884 to merge into k/k |
| [#109469](/kubernetes/kubernetes/issues/109469) | Add cgroup v2 support          | TBD             | TBD     | No owner, not started       |
| [#109547](/kubernetes/kubernetes/issues/109547) | TODO items to address in code  | TBD             | TBD     | No owner, not started       |


## GA Blocker Issues

| Issue #                                         | Description                    | Owner           | PR      | Status                      |
|-------------------------------------------------|--------------------------------|-----------------|---------|-----------------------------|
| [#109469](/kubernetes/kubernetes/issues/109469) | Add cgroup v2 support          | TBD             | TBD     | No owner, not started       |
| [#109547](/kubernetes/kubernetes/issues/109547) | TODO items to address in code  | TBD             | TBD     | No owner, not started       |

## GA+1 Issues

| Issue #                                         | Description                    | Owner           | PR      | Status                      |
|-------------------------------------------------|--------------------------------|-----------------|---------|-----------------------------|
| [#109547](/kubernetes/kubernetes/issues/109547) | TODO items to address in code  | TBD             | TBD     | No owner, not started       |

-------------------

## Other Action Items

