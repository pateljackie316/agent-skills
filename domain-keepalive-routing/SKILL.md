---
name: domain-keepalive-routing
description: Route a domain to a parked or health-checked page by verifying hostname, certificate, and account-scope constraints before handing over manual DNS steps.
---

# Domain Keepalive Routing

## Verify the route before you hand over steps

- Read the official docs for the exact route before you give manual DNS steps or a prompt for another agent to execute.
- Check the constraint that decides the route, such as same-account scope, public-suffix zone eligibility, apex record support, or a paid-plan gate, and name it in the steps you hand over.
- Treat a panel field, toggle, or origin setting as unproven until the official docs or the user's own screenshot shows it exists.
- Believe the user's screenshot over your steps when the two disagree, retract the wrong step in one line, and rebuild the route from what the panel actually shows.
- Label a route unproven when a checker, redirect, or certificate behavior has not been observed on the real hostname yet.

## Check hostname, certificate, and account scope

- Require the serving edge to register the exact hostname being checked, with routing for that name and a certificate for it when https is checked, before you call a domain parked or alive.
- Treat an apex CNAME to any other hostname as not closed, because the edge may have no route or certificate for the checked name even when the target returns 200.
- Treat naming the hostname in a local tunnel ingress config as local routing only, because it does not by itself create public DNS routing or a certificate for that name.
- Check Cloudflare Tunnel account scope before you propose it, because a `cfargotunnel.com` target only proxies DNS records in the same Cloudflare account as the tunnel.
- Keep zone hosting and tunnel routing apart in your explanation, and verify each one separately, because a name that cannot be added as a zone in the tunnel account cannot supply the same-account DNS record a tunnel needs.
- Prefer a route that registers the exact hostname for the user, such as a static-host custom domain, a server virtual host for that name, or a custom-hostname product, over a bare CNAME to a name the edge already knows.

## Hand over the minimal manual flow

- Give the smallest flow that closes the check, with one domain per site or repository where the host allows only one custom domain, and say plainly whether one account can hold many such sites without affecting each other.
- Read current record values such as apex A addresses from the official docs at handoff time instead of recalling them, and tell the user to remove conflicting apex records before adding the new ones.
- Keep parked-page content generic and identical across domains when only a health check matters, and put the domain-specific value only where the host requires it, such as the custom-domain setting itself.
- Before serving identical content across many domains, confirm the registrar's or checker's rules allow it, because bulk identical parked pages can be judged non-compliant bulk parking.
- State which steps the user does by hand when you cannot reach that account, and do not offer to do them in an account you have no access to.
- Write the acceptance test into any prompt for another agent, naming the exact hostname and scheme that must return 200 from outside.

## Accept only on the real domain

- Verify from outside that the real domain's home page returns 200, and check http and https separately, because one can pass while the other fails on certificate or hostname routing.
- Treat a tunnel address, a target domain, or a local curl returning 200 as progress only, never as the domain check passing.
- Treat a "certificate not eligible" or pending message right after a DNS change as a waiting state to recheck, and check for blocking records before you call it a configuration error.
- Tell the user to trigger the registrar or provider recheck only after the real domain returns 200 from outside, so the countdown clears on a passing check.
- Schedule a fallback check before any suspension or deletion deadline when the route is still unproven, and name the fallback route you will switch to if it fails.

## References

- [Cloudflare Tunnel DNS records](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/dns/) for the same-account limit on `cfargotunnel.com` targets. Verify the record can live in the tunnel account before you propose the route.
- [GitHub Pages custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) for current apex record values and custom-domain setup. Verify the current A record values there before you hand them over.

## Alternatives

- Use a URL redirect only when you have evidence the health checker accepts the final page, and keep the direct route ready as the fallback until that evidence exists.
