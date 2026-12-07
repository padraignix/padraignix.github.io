---
layout:     post
title2:     Cryptographic Resiliency - Homelab Edition
title:      Cryptographic Resiliency - Homelab Edition
date:       2026-12-06 21:10:00 -0500
summary:    Taking enterprise cryptographic resiliency practices home. A look at the recent cryptographic developments, what weaker mathematical assumptions could mean for elliptic curves, and how an evidence-driven inventory helps prioritize the journey to quantum-safe infrastructure.
categories: [trench-talk]
math:       true
keywords:   cryptography,crypto-agility,cryptographic-inventory,cbom,pqc,post-quantum,tls,ssh,certificates,homelab
thumbnail:  https://blog.quantumlyconfused.com/assets/crypto-resiliency-homelab/header.png
permalink:  /trench-talk/2026/12/06/cryptographic-resiliency-homelab/
canon:      https://blog.quantumlyconfused.com/trench-talk/2026/12/06/cryptographic-resiliency-homelab/
tags:
  - cryptography
  - crypto-agility
  - pqc
  - homelab
---

## Introduction

<!-- IMAGE: /assets/crypto-resiliency-homelab/header.png — Photo of the homelab rack or a composite of the rack and an anonymized dashboard. Avoid visible serial numbers, asset tags, management addresses and equipment labels. -->
<p>
<a href="/assets/crypto-resiliency-homelab/header.png" data-lightbox="header"><img width="100%" height="100%" src="{{ '/assets/crypto-resiliency-homelab/header.png' | relative_url }}" alt="Cryptographic resiliency in the homelab"></a>
</p>

Well, it's certainly been an interesting week for cryptography!

Between the AI-assisted research into lattice-based cryptography, announcements from government agencies, and changes in direction from some of the largest players in the certificate ecosystem, there's been a lot to digest. For those of us who have been following the post-quantum cryptography (PQC) journey over the years, it feels like the conversation has shifted quite substantially from *when should we start?* to *how quickly can we actually do this?*

I've spent a fair amount of time looking at cryptographic resiliency from an enterprise perspective. However, I thought it would be interesting to take some of those same concepts and apply them to my own homelab. How much of the cryptography in my own environment could I actually account for? How much of it is already post-quantum ready? More importantly, if I woke up tomorrow and needed to move away from a particular algorithm, how would that work?

My homelab has grown over the years to include a handful of Linux systems, containerized services, several network segments, reverse proxies, DNS, home automation, network storage, and a self-hosted Git and container registry. A significantly smaller footprint than an enterprise, sure, but an interesting little system with many of the same dependencies and challenges.

The goal here isn't to build a homelab that can claim to be entirely quantum-safe overnight. It's to make progress toward that goal where I can, improve the classical cryptography where I can't, and understand exactly what remains in the way. 

Throughout, I consolidated and created a nifty tooling setup, dubbed CipherAtlas, which I do plan on making open-source, after I finish the vetting and cleanup of my weekend codejam.

But, let's dive in!

## A bit of history - and quite the week for cryptography!

This didn't start last week. In 1994, Shor showed that factoring and discrete logarithms could be solved efficiently on a sufficiently capable quantum computer. Fast-forward to August 2024, and [NIST published its first three finalized post-quantum standards](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards): ML-KEM for key establishment, and ML-DSA and SLH-DSA for digital signatures. The migration has been underway for some time, with hybrid key exchange already making its way into browsers, TLS libraries and SSH.

What changed this week is the urgency, and the fact that we are now having to think about advances in classical cryptanalysis alongside the longer-term quantum threat.

### November 30th - December 5th

There are two different developments that are worth separating, as they have somewhat blended together in the news over the past week.

On November 30th, Anthropic released four papers relating to lattice cryptography. The results introduce new theoretical quantum attacks on certain structured lattice problems. The [Cryptography Incident Review Group (CIRG)](https://cirg.org/statements/1/) published its assessment, and [Trail of Bits](https://blog.trailofbits.com/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results/) put together a particularly useful technical breakdown on December 1st. The important distinction is between an asymptotic improvement to an attack and a practical attack against the parameters we actually deploy. The research is significant, but it hasn't demonstrated a practical break of ML-KEM or ML-DSA. The most prominent result is a quasi-polynomial-time quantum algorithm for certain structured lattice problems. For today's standardized parameters, the estimated cost is still far greater than that of previously known attacks. Better asymptotic scaling doesn't necessarily mean a cheaper attack at the parameter sizes we use today.

Then, on December 2nd, the [NSA issued guidance](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) urging US National Security Systems to accelerate their PQC transition. A [joint government statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) referred to discoveries affecting existing cryptography. On December 5th, [Anthropic and OpenAI confirmed](https://openai.com/index/joint-statement-recent-advances-cryptography/) that their respective researchers had uncovered mathematical weaknesses independently, unrelated to the lattice papers. The attack methods and affected algorithms have not been publicly specified in that statement. The labs say the findings do not affect the NIST PQC standards and do not present an immediate threat to the public. This is a separate development, not a reason to abandon PQC. [NIST reaffirmed its confidence](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) in its post-quantum standards on December 3rd.

### What the ecosystem is doing about it

The response from the ecosystem is what I find particularly interesting:

- [Let's Encrypt](https://letsencrypt.org/2026/12/03/crypto-algorithms.html) is recommending P-384 for new ECDSA certificates, RSA-3072 as the default for RSA, and is targeting early February 2027 for general availability of Merkle Tree Certificates (MTCs), subject to ecosystem coordination.
- [Mozilla](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) intends to retain hybrid PQC as its preferred key exchange, with P-384 preferred over smaller classical curves when a hybrid is unavailable.
- [Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/) intends to distrust P-256 CA keys starting March 15th, 2027, and separately encourages website operators to move away from P-256 server keys. A leaf using a stronger key may still be affected by the issuing CA above it.
- [Cloudflare](https://blog.cloudflare.com/project-quantum-leap) has accelerated its target for full post-quantum migration from 2029 to 2027.

It's tempting to fill in the blanks and conclude that a specific algorithm has been broken. As of writing this, we don't have the public technical evidence to make that assertion. What we do have is enough direction to start making decisions.

For me, that means two parallel tracks: adopt PQC where the technology supports it, and move to stronger, supported classical options where it doesn't. Neither should be held hostage by the other.

## What if the math changes?

I want to spend a little bit of time on the math here, because the recent recommendations around P-384 make a lot more sense once we understand what they might be responding to.

### Where do the 128 bits come from?

In elliptic curve cryptography, we work with a group of points on a curve. Given a known base point $G$ of order $n$ and a private scalar $d$, we calculate the public key $Q$ through scalar multiplication:

$$Q = dG$$

It's computationally easy to calculate $Q$ from $d$, but determining $d$ given $G$ and $Q$ is the elliptic curve discrete logarithm problem (ECDLP). The security of ECDSA and elliptic curve Diffie-Hellman relies on the difficulty of related discrete logarithm computations, although the protocols use those computations in different ways.

For a well-chosen curve, a generic classical attack such as Pollard's rho requires work on the order of $\sqrt{n}$. Here, $n$ is the order of the subgroup generated by $G$, not the size of a certificate or the coordinate encoding. If $n$ is approximately $2^b$, we can think of the exponent of the work factor as $b/2$:

$$W_{\text{classical}} \sim n^{1/2} \approx 2^{b/2}$$

For P-256, this gives us approximately $2^{128}$ operations. For P-384, it gives us $2^{192}$. This is the origin of the familiar 128-bit and 192-bit classical security estimates. A 256-bit elliptic curve key does not provide 256 bits of classical security!

### What if it isn't a square root anymore?

One particularly interesting hypothesis floating around this week is that the new findings might involve a cube-root attack on elliptic curves. [Neil Madden's December 4th write-up](https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/) discusses this interpretation, including speculation from Alfred Menezes. I want to stress that this is speculation. We do not have a published attack demonstrating that the newly disclosed weaknesses have this complexity, or establishing which curves and conditions it applies to.

But as a thought experiment, what if an applicable classical attack went from work proportional to $n^{1/2}$ to $n^{1/3}$? Using the same approximation for the group order:

$$W_{\text{hypothetical}} \sim n^{1/3} \approx 2^{b/3}$$

For P-256, we'd end up with:

$$\left(2^{256}\right)^{1/3}=2^{256/3}\approx 2^{85.33}$$

Instead of approximately 128 bits of classical security, we'd have a work-factor exponent of approximately 85.3 bits. That's a reduction of about 42.7 bits, or a factor of $2^{42.67}$ (roughly seven trillion) in the idealized operation count. That is quite a change in the assumptions we would be building our systems around!

What about P-384?

$$\left(2^{384}\right)^{1/3}=2^{128}$$

Assuming the same improvement applied to P-384, its idealized work-factor exponent would fall from 192 to 128 bits. In other words, it would retain the approximate classical security margin we previously associated with P-256.

| Curve | Conventional $O(n^{1/2})$ estimate | Hypothetical $O(n^{1/3})$ estimate |
|-------|------------------------------------|-------------------------------------|
| P-256 | 128 bits | 85.3 bits |
| P-384 | 192 bits | 128 bits |
| P-521 | 260.5 bits | 173.7 bits |

Dr. Mark Tehrani [posted](https://lnkd.in/p/dmpNWYmZ) an interesting hypothetical graph illustrating why this is, oversimply, really not good, for our security landscape when looking at known supercompute capabilities.

<p>
<a href="/assets/crypto-resiliency-homelab/menezes.png" data-lightbox="image1"><img width="100%" height="100%" src="{{ '/assets/crypto-resiliency-homelab/menezes.png' | relative_url }}"></a>
</p>

This is not a benchmark of a real attack: constants, memory, precomputation, parallelism, and the cost of each operation matter tremendously. An attack exploiting a particular curve structure might not generalize to other curves. A genuinely faster attack would also have to exploit something beyond the assumptions of the generic group model. We cannot turn these exponents into a dollar cost or a calendar date without knowing the attack. And P-384 is still not quantum-safe; a sufficiently capable fault-tolerant quantum computer running Shor's algorithm would change the picture for both curves.

Nevertheless, this is a useful way of thinking about why moving from P-256 to P-384 is sensible now, even while we continue to work toward PQC. We don't need to claim that a specific mathematical result has been proven in order to increase our classical security margin in response to the new guidance.

For context, [NIST's conventional classical strength estimates](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) put RSA-2048 at approximately 112 bits, RSA-3072 and P-256 at 128 bits, and P-384 at 192 bits. Key lengths across algorithm families are not directly comparable. Nor does this hypothetical elliptic curve attack establish an equivalent weakening of RSA.

### Why PQC is still the direction of travel

The NIST post-quantum standards are based on different mathematical problems. For example, we can illustrate Learning With Errors (LWE) as a system of equations over a finite ring:

$$\mathbf{b}=A\mathbf{s}+\mathbf{e}\pmod q$$

Given public $A$ and $\mathbf{b}$, the aim is to recover the secret $\mathbf{s}$ in the presence of a small error vector $\mathbf{e}$. Remove the error term and we have something resembling an ordinary linear algebra problem. Add it back and things become rather more interesting. The module-lattice problems used in [ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) and [ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) are related, more structured constructions; the equation is only an illustration of the underlying family of problems.

The new lattice research is a reminder that PQC isn't exempt from future cryptanalysis either. But we should not confuse the improved theoretical attacks on certain lattice problems with the separately disclosed weaknesses in traditional cryptography, or interpret them as a demonstrated practical break of the NIST standards.

## Cryptographic resiliency - what am I trying to achieve?

Cryptography tends to be one of those things that we don't see until something goes wrong. A certificate expires, an old client stops connecting after a library update, or an algorithm is deprecated. I've experience them all, whether at the enterprise level, or in my homelab. All of a sudden, something that was seemingly transparent becomes a rather significant dependency.

There is also the timing problem, often illustrated by Mosca's inequality. Let $X$ be how long information must remain confidential, $Y$ how long migration will take, and $Z$ how long until a relevant attack becomes feasible. If

$$X+Y>Z$$

we have a problem. Traffic can be captured today and decrypted later if the original key establishment is broken. This is the harvest-now, decrypt-later concern. Authentication poses a related but distinct problem: the ability to impersonate trusted systems or forge software signatures can undermine future operations. AI-assisted advances in classical cryptanalysis add uncertainty to $Z$ even without a cryptographically relevant quantum computer.

The thing I can influence today is $Y$. How long would it take me to identify everything that depends on a particular algorithm, work out who can change it, test a replacement and deploy that change? That's where crypto-agility comes in. Cryptographic resiliency is a little broader: can I continue operating securely, or recover, as the underlying cryptographic assumptions change?

### Enter CipherAtlas

I put together a small service I dubbed CipherAtlas to help answer these questions in my homelab. There are four main areas I wanted to understand, each providing a different type of evidence:

| Area | The question I'm trying to answer | Evidence |
|------|-----------------------------------|----------|
| Infrastructure inventory | What services do I have, and what do they depend on? | Git-declared services, images and routes |
| Network cryptography | What are my connections actually negotiating and trusting? | TLS/SSH handshakes, certificate chains and host-key verification |
| Software cryptography | What cryptographic dependencies and material might be present inside my applications? | Static software and cryptographic inventories |
| Host cryptography | What do the operating systems and installed tools support? | Local capability and package reports |

All of these feed into a policy and correlation layer, which is where the data starts becoming interesting from an operational perspective. I can look at an individual asset with what I've called a cryptographic passport (or an overview), or I can start with an algorithm, certificate or image and look at the assets that depend on it.

<p>
<a href="/assets/crypto-resiliency-homelab/cipher-diagram.png" data-lightbox="image2"><img width="100%" height="100%" src="{{ '/assets/crypto-resiliency-homelab/cipher-diagram.png' | relative_url }}"></a>
</p>

<p>
<a href="/assets/crypto-resiliency-homelab/cipheratlas.png" data-lightbox="image3"><img width="100%" height="100%" src="{{ '/assets/crypto-resiliency-homelab/cipheratlas.png' | relative_url }}"></a>
</p>

The distinction between those evidence sources is important enough to keep throughout the process. Something declared in Git isn't necessarily running. A library present in an image isn't necessarily being used. An algorithm supported by a host isn't necessarily negotiated. And an observed key doesn't necessarily belong to the system I intended to connect to.

I wanted to keep the service local, avoid granting it access to the Docker socket or requiring a privileged agent on every system, and be fairly conservative about what it collects and retains. With that in mind, let's go through the four areas and what I was able to get out of them.

## 1. Infrastructure inventory - what am I protecting?

### How it works

My Git repository contains the Compose definitions for the containerized services. CipherAtlas reads those definitions from my self-hosted Forgejo instance and extracts the declared service, image reference, host relationship and eligible HTTPS routes from the Traefik labels. It doesn't execute the Compose files or perform a broad network scan. The domains and registries it can assess are restricted to those I've approved.

There's another useful property here: I can distinguish a shared software artifact from the individual services using it. If two applications each declare the same PostgreSQL image and platform, I don't need to scan that artifact twice. I do, however, need to know about both applications when deciding whether to upgrade it.

### What I found

| Inventory category | Result |
|--------------------|-------:|
| Docker deployment definitions | 31 |
| Docker hosts | 4 |
| Declared container services | 39 |
| Declared image references and platform pairs | 25 |
| HTTPS candidates identified in the definitions | 19 |
| Cryptographic passports across the collected inventory | 49 |

This is a small environment by enterprise standards, but there are already 39 services and only 25 image references to reason about. The 49 passports include the container services as well as Linux hosts, explicitly modeled applications and appliances. They aren't 49 unique cryptographic implementations.

An important refinement was handling locally built images. A bare image tag might accidentally be interpreted as a public registry reference, and a mutable tag doesn't prove what is currently running. For a few custom images, I mirrored the exact running artifacts into my private registry and recorded immutable manifest references, without opening up additional network access or restarting the services. For the remainder, reconciling the registry-resolved image with the actual running image is a future enhancement.

From an operational perspective, this is my scope and my starting denominator. Before I talk about percentages of systems migrated or time to remediate, I need to know what I'm counting.

## 2. Network cryptography - what are we actually negotiating?

### How it works

I use OpenSSL and OpenSSH to establish connections to known endpoints. For TLS, I look at the default negotiation with the assessment client, specifically test hybrid key establishment, validate the certificate against the hostname and trust store, and retain the presented chain's public metadata. For SSH, I look at the negotiated key exchange and host-key algorithm, and check the observed server fingerprint against an independently established trust pin. No user credentials or private keys need to be collected for these assessments.

Using a recent OpenSSL build with PQC support, a simplified test looks like this (with a placeholder for a service you administer):

```bash
HOST=service.example.com
openssl s_client -connect "$HOST:443" -servername "$HOST" \
  -verify_hostname "$HOST" -verify_return_error -tls1_3 -brief </dev/null
```

Then I can specifically test a hybrid group:

```bash
openssl s_client -connect "$HOST:443" -servername "$HOST" \
  -verify_hostname "$HOST" -verify_return_error -tls1_3 \
  -groups X25519MLKEM768 -brief </dev/null
```

The first test describes the negotiation under those client settings. The second demonstrates that this particular hybrid group works when offered on its own. Those are different claims. I can't infer that every client connecting to the service will negotiate the same group.

### Key exchange vs. authentication

A TLS connection has multiple cryptographic jobs. It needs to establish shared secrets, authenticate the other party, and protect the application data. The algorithms used to do those jobs are not necessarily the same.

The `X25519MLKEM768` group, described in [RFC 10024](https://datatracker.ietf.org/doc/html/rfc10024), combines traditional X25519 key agreement with ML-KEM-768. Conceptually, the shared secrets are combined and fed into the TLS key schedule:

$$K_{\text{input}}=K_{\text{ML-KEM}}\parallel K_{\text{X25519}}$$

The standardized construction aims to retain security if one component is compromised, subject to the other component remaining secure and the construction being properly implemented. The actual traffic keys are derived by the TLS key schedule; neither of the individual secrets is directly used as the traffic key.

That doesn't change the certificate's signing algorithm. I can negotiate hybrid key establishment and still authenticate the server with an RSA or elliptic curve certificate. This is meaningful progress against harvest-now, decrypt-later, not proof of quantum-safe authentication.

<p>
<a href="/assets/crypto-resiliency-homelab/cipher-host.png" data-lightbox="image4"><img width="100%" height="100%" src="{{ '/assets/crypto-resiliency-homelab/cipher-host.png' | relative_url }}"></a>
</p>

### What I found - TLS and SSH

| Measurement | Result |
|-------------|-------:|
| TLS endpoints assessed | 22 |
| TLS endpoints with validated identity | 22/22 |
| TLS endpoints with verified hybrid key exchange | 21/22 (95.5%) |
| SSH endpoints assessed | 7 |
| SSH endpoints with independently verified identity | 7/7 |
| SSH endpoints with verified hybrid key exchange | 7/7 |

All 21 hybrid TLS endpoints negotiated `X25519MLKEM768` with my assessment client. On the SSH side, six negotiated a hybrid involving SNTRUP761 and X25519; the other negotiated ML-KEM-768 with X25519. All seven were still using Ed25519 host keys for authentication.

The interesting thing is that much of this hybrid support was already there! Thanks to relatively up-to-date software, the exercise was largely about proving it rather than upgrading all of those services. The remaining TLS endpoint is associated with my software supply-chain infrastructure and is a priority for remediation.

The SSH identity verification was an immediate improvement. Initially, only one endpoint had an independently established pin in CipherAtlas. I collected the public host-key fingerprints directly from trusted administrative sessions, including the separate Git SSH service, and compared them with the observed fingerprints:

```bash
ssh-keygen -E sha256 -lf /etc/ssh/ssh_host_ed25519_key.pub
```

All seven now match. This improves the assurance of the observations; it does not change the server's authentication algorithm or automatically enforce a new SSH policy across my clients.

### What I found - certificate relationships

The network data showed the relationship between the certificates and the individual services. Across the 22 TLS endpoints, I observed six distinct leaf certificates:

| Leaf certificate category | Unique certificates | Endpoints |
|---------------------------|--------------------:|----------:|
| RSA-4096 wildcard | 3 | 19 |
| RSA-2048 appliance certificates | 2 | 2 |
| ECDSA P-256 certificate | 1 | 1 |
| **Total** | **6** | **22** |

The three wildcard certificates were presented by groups of 12, 5 and 2 services, respectively. This was the result of a simplification of my Traefik setup early on with the homelab development - I wanted to keep the inventory lower initially. Including the presented issuers, the collector found 12 unique certificates and 67 certificate occurrences across the chains.

<p>
<a href="/assets/crypto-resiliency-homelab/cipher-cert.png" data-lightbox="image5"><img width="100%" height="100%" src="{{ '/assets/crypto-resiliency-homelab/cipher-cert.png' | relative_url }}"></a>
</p>

A wildcard SAN tells me which names a certificate *could* cover, not which endpoints actually present it. The relationships here were established by comparing observed leaf fingerprints. Likewise, a certificate found higher up in a chain has a different role from the server's own public key. A P-384 leaf certificate isn't enough if an issuing CA is using a disallowed key.

This is where a certificate inventory gets quite useful from a remediation perspective. If one shared certificate needs replacing, I might address twelve policy observations with one change to the certificate lifecycle. On the flip side, that change has twelve services in its blast radius. I'll want to make sure I've tested all of them, not just the one I happened to look at first.

The two appliance endpoints are a good example of why I shouldn't boil this down to a green checkmark. They negotiated hybrid TLS key establishment but presented RSA-2048 leaf certificates. They need a different remediation plan from the server still using classical key establishment and P-256 authentication. I also have to look beyond reverse proxies: the HTTPS connection to a database-related route is not evidence of the native database protocol's cryptography.

## 3. Software cryptography - what's inside the applications?

### How it works - SBOMs, CBOMs and Trivy

A network inventory is a good starting point, but it won't tell me about a library that signs a software update, validates a JWT, encrypts a file, or makes an outbound connection to another service. For that, I need to understand the software itself.

This is where a Software Bill of Materials (SBOM) and a Cryptography Bill of Materials (CBOM) come in. A traditional SBOM tells me about the components and versions present in a software artifact. A CBOM adds information about cryptographic assets, algorithms and parameters. In an ideal world I'd also know which code paths invoke those algorithms and why. That's a substantially harder problem than gathering a package inventory.

I use [Skopeo](https://github.com/containers/skopeo) to resolve an image reference to a platform-specific manifest digest, then [Trivy](https://trivy.dev/docs/v0.75/guide/scanner/crypto/) to scan the immutable image from the registry. This matters when the same image tag can point to different artifacts for ARM64 and AMD64. In simplified form, after resolving the manifest digest for the intended platform:

```bash
trivy image --image-src remote --platform linux/amd64 \
  --scanners crypto --format cyclonedx --output crypto-bom.json \
  'docker.io/library/python@sha256:<platform-manifest-digest>'
```

The placeholder needs to be replaced with the resolved digest. Trivy's experimental crypto scanner inventories supported certificate and key files in the image, principally PEM and DER material identified by recognized file extensions. It represents the detected certificates, keys and algorithms alongside the software components in the [CycloneDX](https://cyclonedx.org/capabilities/cbom/) inventory. It doesn't execute the image, discover every crypto call in an arbitrary binary, or inventory mounted or dynamically generated material. OpenSSH key formats, JKS and PKCS#12 are among its current format gaps. The scanner is not a source-code crypto analysis tool.

CipherAtlas extracts two quite different things from that report:

- **Library candidates:** component names and versions matching recognized cryptographic implementations, runtimes or packages. These give me an indication of which software could provide cryptographic capabilities, augmented by conservative upstream version-based hints where available.
- **Static cryptographic assets and algorithms:** evidence of the certificates, keys and associated algorithms Trivy found. Where the available metadata establishes their role or location, I can distinguish things like a certificate signature, a certificate public key, or material associated with a trust store. If the metadata doesn't establish the context, the usage or scope remains unknown.

### What do the library findings actually mean?

This is worth digging into a little bit. If I see an OpenSSL, OpenSSH or Go library in the software inventory, what can I actually do with that information?

The current view is essentially a combination of a component inventory and an initial assessment of capability. It is not telling me that the component is vulnerable, that a particular algorithm is active, or that the service is quantum-safe. I want it to help identify *where to investigate and what to change*.

For example, the following are representative interpretations of the version hints used by CipherAtlas today:

| Candidate in the BOM | What I can infer from upstream documentation | What I would do next |
|----------------------|----------------------------------------------|----------------------|
| OpenSSL / libssl / libcrypto, 3.5+ | [OpenSSL 3.5](https://openssl-library.org/news/openssl-3.5-notes/) added standardized ML-KEM, ML-DSA and SLH-DSA support. | Identify the binary actually linked to the library, inspect the providers and application settings, and test the protocol or signing operation. |
| OpenSSH 9.0+ | [OpenSSH](https://www.openssh.org/pq.html) has offered hybrid SNTRUP key exchange by default since 9.0. | Determine whether this is a client, a server or an unused utility. Check actual server configuration and negotiated KEX. |
| OpenSSH 9.9+ | Added ML-KEM-768/X25519 support; it became the preferred default in 10.0. | Verify both peers support it and that policy allows it; confirm with an actual handshake. |
| Go `stdlib` 1.24+ | [Go 1.24](https://go.dev/doc/go1.24) supports hybrid X25519MLKEM768 in its TLS implementation, enabled by default when curve preferences are unset. | Identify the relevant Go executable, build version and TLS configuration; assess the connection it actually terminates or originates. |
| Go `golang.org/x/crypto` | An independently versioned collection of cryptographic packages, not the Go standard library version. | Determine which packages are imported and their usage. A module version alone doesn't establish the TLS implementation's capabilities. |
| Other providers/runtimes (e.g. GnuTLS, Rustls, Java, Python cryptography) | Candidate dependencies requiring implementation-specific research; not all have version-to-capability rules in the current service. | Check vendor documentation, provider/backend, supported build and the actual application call path. |

A row saying *upstream capability candidate* means the recognized version meets a reference threshold. It does not mean CiperAtlas has run those algorithms inside the image. Distribution backports, build flags, providers and application configuration can all change what is available. The OpenSSL rows, for example, are grouped by library family/version, so a single image may contain more than one version. Go `stdlib`, the Go toolchain package and `golang.org/x/crypto` should not be treated as interchangeable versions. If the service doesn't have a trustworthy rule for a component, it reports the capability as unknown.

This gives me a path to investigating both **blockers** and **opportunities**. If a critical TLS terminator has a library too old for the hybrid groups I want, I may need a software upgrade rather than a certificate change. If its library already has the right capabilities, the work might instead be verifying configuration and client compatibility. If an image contains Go code that was compiled with a pre-PQC toolchain, updating the base image's OpenSSL package may do absolutely nothing for that Go binary. It may need to be rebuilt with a newer toolchain. That is exactly the kind of dependency I want to identify before I start a migration.

<p>
<a href="/assets/crypto-resiliency-homelab/cipher-software.png" data-lightbox="image6"><img width="100%" height="100%" src="{{ '/assets/crypto-resiliency-homelab/cipher-software.png' | relative_url }}"></a>
</p>

### What about the algorithm findings?

Suppose I see a P-256 or RSA-2048 finding in the static image assessment. My policy currently disallows those algorithms. Should I immediately redeploy the application? Not necessarily. I first need to understand *what* it found.

| Static evidence | What it means | Appropriate response |
|-----------------|---------------|----------------------|
| P-256 in trust-store material | A detected certificate or related algorithm in a bundle may participate in validation. | Review the CA and trust-store lifecycle; determine actual use and whether a vendor update resolves it. Don't blindly delete roots. |
| RSA-2048 in an application certificate | An artifact contains classical certificate material, potentially used by an application. | Establish whether the service loads/presents that certificate, then plan supported rotation if relevant. |
| Private-key material count | The scanner identified supported key material; the current normalized count does not establish its location, purpose or live use. | Investigate securely in the original artifact. If an unintended live secret was baked into the image, rotate/revoke it and rebuild. |
| SHA-256 | A hash algorithm has been identified. | Establish its role; don't confuse a SHA-256 fingerprint with the size or strength of an asymmetric key. |
| ML-KEM-related evidence or a capable library | There is static material or potential implementation support. | Verify real key establishment in the relevant protocol; do not count presence as PQC adoption. |
| Unknown algorithm or usage | The available evidence or policy isn't sufficient to classify it. | Enrich the evidence and assess its relevance rather than declaring it safe or unsafe by default. |

These are examples of how I'd triage a finding, not a list of confirmed secrets or vulnerabilities in my environment. A certificate signature made using ECDSA and SHA-256, for instance, does not tell me that the issuing key was P-256. I need the issuer public-key information to make that determination. Equally, an old root certificate in a trust bundle isn't necessarily the certificate being presented by my TLS service, and a hash used for integrity might have a very different risk profile from a deprecated hash used for signatures.

<p>
<a href="/assets/crypto-resiliency-homelab/cipher-software2.png" data-lightbox="image7"><img width="100%" height="100%" src="{{ '/assets/crypto-resiliency-homelab/cipher-software2.png' | relative_url }}"></a>
</p>

### What I found - the software inventory

| Measurement | Result |
|-------------|-------:|
| Image references assessed with fresh evidence | 24/25 (96%) |
| Declared services linked to fresh static image evidence | 38/39 |
| Library candidate entries across the image reports | 88 |
| Static algorithm observations prohibited by my policy | 46 |
| Static algorithm observations classified as transitional | 22 |
| Static algorithm observations classified as unknown | 181 |

The library count is a sum of candidate entries per report, not 88 distinct cryptographic libraries across the environment. Multiple images often share a base layer or a trust bundle. Multiple services can also share one image report.

The large unknown count is interesting in itself. The scanner's evidence is incomplete, some algorithm usages aren't established, and my policy doesn't have a rule for everything. This is something that will evolve as I investigate and dive deeper. Some context is also lost during normalization: for instance, I need to improve how the monitor follows the relationships between certificate, key and algorithm entries in the CycloneDX report. I would rather see the unknowns than have the monitor infer that they are all acceptable. The next step is to identify which of those observations represent real cryptographic dependencies and which are artifacts of static inventory or missing normalization/context.

The operational value is ultimately in connecting these findings to the deployments and their owners. I can start with a vulnerable or soon-to-be-deprecated algorithm or implementation, identify the potentially affected artifacts, see which services declare them, and prioritize deeper investigation. That turns a large pile of CBOM data into a manageabl improvement list. It still takes human judgment, runtime evidence and vendor guidance to close the loop.

## 4. Host cryptography - what can the systems support?

### How it works

I also wanted to understand the cryptographic capabilities of the underlying Linux systems. A modern container may ship its own libraries and a self-contained runtime, whereas a service installed directly on the host may rely on the operating system's crypto stack. Knowing only one of those layers doesn't give me the full picture.

A small unprivileged Python healthcheck queries the local tools and package manager. It collects version information, supported OpenSSL KEM and signature algorithms, OpenSSH client KEX capabilities, effective server configuration where readable, public host-key fingerprints and selected package metadata. It also records limited indicators such as the presence of a crypt device mapping.

For example, on one of my hosts, I might use:

```bash
openssl version -a
openssl list -kem-algorithms
openssl list -signature-algorithms
ssh -V
ssh -Q kex
```

This is a local capability report, not a proof that every application on the host links to the same OpenSSL library or uses the listed algorithms. The system's `openssl` command may support something that a separately linked reverse proxy doesn't. To validate the latter, I'd need to inspect its actual build/runtime libraries and assess the protocol it serves.

### What I found

The host and network inventories complement one another. The host report tells me which changes might be possible through an OS/library upgrade; the network report helps verify the outcome of those changes. If the host is already capable but the network connection remains classical, I have a much more focused question to investigate.

## Putting it together - findings, policy and remediation

Collecting this data is only half of the problem. The other half is making it usable.

CipherAtlas stores normalized observations locally and evaluates them against a configurable cryptographic policy. I can set a hardened classical baseline, flag particular algorithms for migration, and recognize approved PQC or hybrid options. The policy is separate from the evidence. If guidance changes tomorrow, I can revisit the observations rather than start the inventory from scratch. The service retains evidence type and freshness, and correlates results into passports for individual assets.

<p>
<a href="/assets/crypto-resiliency-homelab/cipher-policy.png" data-lightbox="image8"><img width="100%" height="100%" src="{{ '/assets/crypto-resiliency-homelab/cipher-policy.png' | relative_url }}"></a>
</p>

For example, my local baseline disallows P-256 and RSA-2048, treats RSA-4096 as transitional, and accepts P-384 as a stronger classical option. Those are policy choices, not universal declarations of exploitability. Hybrid key exchange, certificate authentication and symmetric protection need separate evaluations. I also don't want an unknown to quietly become a pass because the tool can't classify it.

A useful way of thinking about remediation is to separate observations from actions. A policy finding on a certificate shared by twelve services may correspond to a single lifecycle change. A version-based software capability hint may lead to a test rather than an upgrade. An unsupported algorithm in a device's firmware may require a vendor engagement or a documented exception rather than a configuration change.

## What's next - closing the gap between now and quantum-safe

### First, what can I change today?

The inventory has given me a fairly practical set of priorities. I have one particularly interesting dependency: the HTTPS service that supports my self-hosted source code and container registry. It still negotiates classical X25519 with the assessment client and presents an ECDSA P-256 certificate. Given its role, and isolated nature, I should be able to address that rather quickly - enable hybrid key establishment with a tested upgrade if required, and transition its certificate to P-384.

Why not just wait for the post-quantum certificates? As we saw in the math above, P-384 buys us a stronger classical security margin today, including in the hypothetical cube-root scenario. [Let's Encrypt's December 3rd guidance](https://letsencrypt.org/2026/12/03/crypto-algorithms.html) specifically recommends defaulting to P-384 for ECDSA end-entity requests. Chrome's announced March 15th, 2027, change applies to P-256 CA keys; its separate recommendation is to migrate server keys away from P-256 too. I have to assess both the leaf and the issuing path.

### Then, Merkle Tree Certificates (MTCs)

Post-quantum key establishment is already rather accessible in many environments. Post-quantum authentication in the Web PKI has been a somewhat more interesting problem. Traditional TLS certificates and chains are quite compact, particularly with elliptic curves. Simply replacing every signature and public key in a chain with much larger post-quantum equivalents has a cost, including handshake size, latency and compatibility.

This is where [Merkle Tree Certificates](https://letsencrypt.org/2026/06/03/pq-certs) come into the picture. Conceptually, a CA can commit to a batch of certificates using a tree of hashes. Each internal node is calculated from its children, for example:

$$h_{\text{parent}}=H(h_{\text{left}}\parallel h_{\text{right}})$$

This is a simplified illustration. Rather than needing a separately transmitted CA signature for every certificate, a verifier can use an inclusion proof against a trusted signed tree commitment. For a balanced tree with $N$ leaves, that proof is on the order of $\log_2N$ sibling hashes. With about a million entries, that's approximately 20 hashes. The MTC design uses signed landmarks and client trust state to reduce the authentication data needed in the common case. The server still needs to prove possession of its own private key using an appropriate signature algorithm.

Let's Encrypt is working toward ML-DSA-based MTC issuance, targeting early February 2027 for general availability, contingent on implementation and ecosystem coordination.

This is the other half of the roadmap. Hybrid key establishment addresses much of the confidentiality concern, but we need quantum-resistant authentication too. P-384 is a sensible bridge where PQC authentication isn't available today. It's not the destination.

## Conclusion

Well, that was quite the rabbit hole!

This past week has been a rather good reminder that cryptographic strength is based on our understanding of mathematical problems at a point in time. That understanding can change, whether through new mathematical research, advances in quantum computing or improvements in classical cryptanalysis. We should take the developments seriously, but we shouldn't panic or treat every speculative attack as a confirmed break. Making rushed changes without understanding their dependencies can be a rather effective way to introduce new risks of our own.

What started as a curiosity about what my homelab is turning into a small cryptographic resiliency program. I now have a much clearer picture of assets, endpoints and the software and hosts supporting them. I know which certificates are shared, where hybrid key establishment is already working, where classical authentication remains, and which parts of the inventory still need attention. Most importantly, I have a plan to move forward. I'm also looking forward to getting this opensourced. While not much of this is groundbreaking work, it could be nice to have a somewhat turnkey solution for homelabbers everywhere. If I can help in that aspect, great.

My takeaway is that we need to get to quantum-safe cryptography as quickly as we reasonably can, but not panic. Where the ecosystem doesn't support it yet, we can still make meaningful improvements to the classical security margin and prepare for the migration. We shouldn't wait for every piece to be ready, and we shouldn't make the perfect the enemy of the good. The steps we take now to build an accurate inventory, understand the relationships and improve our ability to migrate quickly, will be useful regardless of "what" approach ends up being the right direction.

There will inevitably be another interesting week in cryptography. I'd much rather spend it working through a known set of dependencies and a tested plan than trying to figure out where they are in the first place.

Thanks folks, until next time!