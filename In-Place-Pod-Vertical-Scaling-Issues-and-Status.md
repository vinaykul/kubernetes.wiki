# Objective

Track the latest state and action items for [In-Place Pod Vertical Scaling](https://github.com/kubernetes/kubernetes/pull/102884/) feature

## Release Milestone Targets

| Stage | Milestone |
|-------|-----------|
| Alpha | v1.27     |
| Beta  | v1.28     |
| GA    | v1.30     |
---------------------

## Alpha Blocker Issues

| Issue #                                         | Description                    | Owner           | PR      | Status                      |
|-------------------------------------------------|--------------------------------|-----------------|---------|-----------------------------|
| [#9043](/kubernetes/kubernetes/issues/9043)     | In-place Pod Update feature    | @vinaykul       | [#102884](https://github.com/kubernetes/kubernetes/pull/102884) | PR approved by SIG-API (Tim Hockin) and SIG-Sched (@Huang-Wei). Awaiting SIG-node (Derek) LGTM |
| [#9043](/kubernetes/kubernetes/issues/110890)   | KEP update, documentation items   | @vinaykul       | TBD | Not started |
| [#109469](/kubernetes/kubernetes/issues/109469) | Add cgroup v2 support          | @vinaykul       | [#102884](https://github.com/kubernetes/kubernetes/pull/102884)     | Merged      |
| [#115494](/kubernetes/kubernetes/issues/115494) | ResizePolicy rename, set defaults | @vinaykul       | TBD     | Merged      |

## Beta Blocker Issues
| Issue #                                         | Description                    | Owner           | PR      | Status                      |
|-------------------------------------------------|--------------------------------|-----------------|---------|-----------------------------|
| [#107911](/kubernetes/kubernetes/issues/107911) | Add CRI support to containerd  | @ruiwen-zhao    | [#6517](https://github.com/containerd/containerd/pull/6517) | FIXED. containerd 1.6.9 has fix. COS needs to pick it up |
| [#109547](/kubernetes/kubernetes/issues/109547) | TODO items to address in code  | TBD             | TBD     | No owner, not started       |
| [#109553](/kubernetes/kubernetes/issues/109553) | Add /resize subresource to update pod resources | TBD | TBD | No owner, not started      | 
| [#109905](/kubernetes/kubernetes/issues/109905) | Add E2E test case to revert resize patch | TBD | TBD | No owner, not started      |
| [#110490](/kubernetes/kubernetes/issues/110490) | Add E2E test for scheduler, fix review items | @wangchen615 | Done | PRs merged     |
| [#109905](/kubernetes/kubernetes/issues/111592) | Handle image update when awaiting resize | TBD | TBD | No owner, not started      |
| [#111877](/kubernetes/kubernetes/issues/111877)  | Add resize E2E tests in test/e2e_node | TBD | TBD | No owner, not started      |
| [#114123](/kubernetes/kubernetes/issues/114123)  | Handle cpu.request=1m for pod create/resize | TBD | TBD | No owner, not started      |
| [#114202](/kubernetes/kubernetes/issues/114202)  | Add support for memory.request with cgroupv2 | TBD | TBD | No owner, not started      |
| [#114159](/kubernetes/kubernetes/issues/114159)  | Verify extended resources are reported in podstatus | TBD | TBD | No owner, not started |
| [#113857](/kubernetes/kubernetes/issues/113857)  | Use libcontainer to update pod cgroups | TBD | TBD | No owner, not started      |
| [#114888](/kubernetes/kubernetes/issues/114888)  | E2E Test cases for in-place resize | TBD | TBD | No owner, not started      |
| [#114888](/kubernetes/kubernetes/issues/116431)  | Run in-place resize e2e tests in parallel | TBD | TBD | No owner, not started      |
| [#112264](/kubernetes/kubernetes/issues/112264)  | Investigate long delay in pod resize apiStatus update | TBD | TBD | No owner, not started      |
| [#117765](/kubernetes/kubernetes/issues/117765)  | Use max(Spec.Res.Req, Status.Res.Req) instead of AllocatedResources | TBD | TBD | No owner, not started      |

## GA Blocker Issues

| Issue #                                         | Description                    | Owner           | PR      | Status                      |
|-------------------------------------------------|--------------------------------|-----------------|---------|-----------------------------|
| [#109547](/kubernetes/kubernetes/issues/109547) | TODO items to address in code  | TBD             | TBD     | No owner, not started       |

## GA+1 Issues

| Issue #                                         | Description                    | Owner           | PR      | Status                      |
|-------------------------------------------------|--------------------------------|-----------------|---------|-----------------------------|
| [#109547](/kubernetes/kubernetes/issues/109547) | TODO items to address in code  | TBD             | TBD     | No owner, not started       |
| [#109547](/kubernetes/kubernetes/issues/114203) | Adm controller for early 'Infeasible' signal  | TBD | TBD  | No owner, not started       |
| [#113838](/kubernetes/kubernetes/issues/113838) | TODO - remove pull-kubernetes-e2e-inplace-pod-resize-containerd-main-v2  | vinaykul             | TBD     | Not started       |

-------------------

## Other Action Items

