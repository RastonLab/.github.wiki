# How to setup a custom domain for your instance

Domain providers differ in what setting they offer, where those are located in the interface, and what those settings are called. The following shows the two records your domain provider needs:

Look for where you can enter custom DNS records. I created the following records:

| Host name             | Type | TTL    | Data                             |
| --------------------- | ---- | ------ | -------------------------------- |
| subdomain.example.com | A    | 1 hour | Linode's IP address              |
| subdomain.example.com | NS   | 1 hour | Linode's name server address(es) |

---

In the Linode dashboard, to to the `Domains` tab on the left side of the screen. Select `Create Domain` and enter your domain (same as the `host name` above), email address associated with that domain, and the Linode instance that you want to associate with that domain.
