# Custom domains and HTTPS

Every app and page gets a generated HTTPS hostname. App hostnames include the first three characters of your tenant id. You can add custom domains in the template, with the SDK, or in the dashboard.

<LearningGoals>
- How generated hostnames work.
- How to attach a domain with a `CNAME` record.
- How TLS provisioning and domain removal behave.
</LearningGoals>

## Default hostname

App hostnames look like `<resource-name>-<tenant-prefix>.<root-domain>`. The prefix is the first three characters of your tenant id, which keeps names unique across tenants. So `my-app` in a tenant starting with `a1b` becomes `my-app-a1b.dorca.dev`.

The root domain depends on the environment. Run `cloud list` or `cloud info <elementId>` to see the exact hostname.

## Attaching domains in the template

Add a `domains` array to the resource:

```yaml
Resources:
  my-app:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
    domains:
      - domainName: app.example.com
      - domainName: api.example.com
```

Dorca Cloud creates a domain record for each name if needed and attaches it to the element. Domain names must be valid fully qualified hostnames and must be unique within the resource.

Hostnames are normalised to lowercase. A scheme or path is stripped by the domain API, but keep the template value as a plain hostname:

```yaml
domains:
  - domainName: www.example.com
```

## Finding the DNS target

When a domain is attached, the platform returns a target hostname. Point a `CNAME` record at it:

```text
www.example.com.    CNAME    d-1a2b3c4d5e6f.dorca.dev.
```

Use the SDK to read the target before or after attaching:

```javascript
const target = await cloud.getDomainTarget("www.example.com");
console.log(target.domainTarget);
```

```javascript
const element = cloud.use(elementId);
const attached = await element.addDomain("www.example.com");

console.log(attached.domainId, attached.domainTarget);
```

`addDomain()` returns `{success, domainId, domainTarget}`. `getDomainTarget()` returns `{success, domainTarget}`.

DNS propagation can take a few minutes. TLS is provisioned after the name resolves to the platform edge. While waiting, confirm the record with `dig` or one of the [DNS lookup tools](#dns-not-resolving).

## HTTPS and certificates

Certificates are managed by the platform. You do not upload a certificate or run an ACME client.

A newly attached domain is not immediately ready:

1. The DNS record must resolve to the returned target.
2. Dorca Cloud requests and validates a certificate.
3. The certificate is installed on the edge.

Requesting the domain over HTTPS too early can produce a TLS error. Wait for DNS and certificate provisioning, then retry.

## Multiple domains

A single element can serve several hostnames:

```yaml
domains:
  - domainName: example.com
  - domainName: www.example.com
  - domainName: app.example.com
```

Apex domains and wildcard records depend on the DNS features of your provider. Many providers support a root-level CNAME through CNAME flattening or an ALIAS/ANAME record, [Cloudflare](https://developers.cloudflare.com/dns/cname-flattening/), [DNSimple](https://support.dnsimple.com/articles/alias-record/), [AWS Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html) and [Bunny DNS](https://bunny.net/docs/dns/records) are common examples. If your provider does not, use a subdomain such as `www`.

## Removing domains

Removing a `domains` entry from the template does not detach it from an existing element. Dorca Cloud merges domains on update. Use the SDK or dashboard to detach:

```javascript
await element.removeDomain("www.example.com");
```

This detaches the domain from the element. The domain record itself is not deleted, so it can be attached elsewhere later.

## Listing domains

```javascript
const result = await element.listDomains();
for (const domain of result.domains) {
    console.log(domain.domainName);
}
```

The dashboard shows the same list together with the DNS target and certificate state.

## Validation rules

- **Format**, Fully qualified hostname such as `app.example.com`.
- **Lowercase**, Names are normalised to lowercase.
- **Duplicates**, The same hostname cannot appear twice in one resource.
- **Scheme**, `https://` is stripped by the domain API; omit it in templates.
- **Path**, A path suffix is stripped by the domain API; use a hostname only.

## Common problems

### DNS not resolving

Check the record type and value. The target is a hostname, not an IP address:

```bash
dig +short www.example.com CNAME
```

No terminal at hand? These tools run the same lookup from resolvers around the world:

- [DNS Checker](https://dnschecker.org/) checks how a `CNAME` resolves across many locations.
- [Google Admin Toolbox Dig](https://toolbox.googleapps.com/apps/dig/) queries a specific record type at a chosen resolver.
- [MXToolbox DNS Lookup](https://mxtoolbox.com/DNSLookup.aspx) lists the records a domain currently publishes.
- [WhatsMyDNS](https://www.whatsmydns.net/) shows propagation for a record over time.

### SSL certificate error

The certificate may still be provisioning, or DNS may point somewhere else. Confirm the `CNAME` target matches the value returned by `addDomain()` or `getDomainTarget()`. See [Troubleshooting](/docs/troubleshooting/) for the exact error text.

### Domain attached to the wrong element

Detach it from the old element and attach it to the new one:

```javascript
await cloud.use(oldElementId).removeDomain("www.example.com");
await cloud.use(newElementId).addDomain("www.example.com");
```

### Works without `www` but not with it

Attach both names explicitly. Dorca Cloud doesn't create a `www` alias automatically.

<QuickCheck
    question="A custom domain was just attached, but HTTPS fails immediately. What should you check first?"
    options={["That the app has a volume mounted", "That the CNAME points at the returned domain target and DNS has propagated", "Offer the domain a complimentary cookie and a firm handshake"]}
    answer={1}
>
Check that the `CNAME` record points at the returned `domainTarget` and that DNS has propagated. Certificate provisioning starts after the name resolves; it is not instant.
</QuickCheck>

<Recap>
- Every app and page has a generated HTTPS hostname. App hostnames include the first three characters of the tenant id.
- Attach custom domains with `domains[].domainName`.
- Point a `CNAME` at the returned target.
- Removing a template entry does not detach an existing domain; use `removeDomain()`.
</Recap>

<NextStep
    prevHref="/docs/health-checks/"
    prevTitle="Health checks"
    href="/docs/volumes/"
    title="Persistent volumes"
    description="Keep uploads and local data across container replacements."
/>
