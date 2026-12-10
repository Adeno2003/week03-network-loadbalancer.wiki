# Docker Network Load Balancer

Nginx receives requests on host port 8080 and forwards them to either of two private Docker Compose backends. Use `http://localhost:8080/healthz` to verify the response and see which backend served it.

## Testing runbooks

| Week | Topic | Pull request |
| --- | --- | --- |
| 4 | Backend failure and recovery | [PR #3](https://github.com/Adeno2003/week03-network-loadbalancer/pull/3/files) |
| 5 | Failover baseline | [PR #7](https://github.com/Adeno2003/week03-network-loadbalancer/pull/7/files) |
| 6 | Health endpoint diagnosis | [PR #11](https://github.com/Adeno2003/week03-network-loadbalancer/pull/11/files) |
| 7 | Backend network isolation | [PR #10](https://github.com/Adeno2003/week03-network-loadbalancer/pull/10/files) |
| 8 | Nginx retry logs | [PR #9](https://github.com/Adeno2003/week03-network-loadbalancer/pull/9/files) |
| 9 | Backend recovery verification | [PR #6](https://github.com/Adeno2003/week03-network-loadbalancer/pull/6/files) |
| 10 | Integration CI acceptance criteria | [PR #8](https://github.com/Adeno2003/week03-network-loadbalancer/pull/8/files) |

[Issue #4](https://github.com/Adeno2003/week03-network-loadbalancer/issues/4) records the original failover exercise. [Integration PR #5](https://github.com/Adeno2003/week03-network-loadbalancer/pull/5) adds automated health, distribution, port isolation, failover, and recovery checks. Its [GitHub Actions run](https://github.com/Adeno2003/week03-network-loadbalancer/actions/runs/47058329720) passed. Use the Checks tab to match results to the commit being reviewed.
