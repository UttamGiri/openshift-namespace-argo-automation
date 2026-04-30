# OpenShift namespaces, RBAC, GitHub Actions, and GitOps automation

This document captures **requirements**, **recommended patterns**, and **workflows** for automating namespace lifecycle, RBAC, CI/CD integration, and **predictable Git-driven operations** with a clear blast-radius story for teams and environments.

> **Assumption:** Your chosen **GitOps or CI apply path** (for example OpenShift GitOps, Flux, or plain `oc apply` from Actions) is **already available per cluster** (or per environment). The automation below **configures** namespaces, RBAC, and documentation links—it does not replace cluster install runbooks.

---

## 1. Goals and non-goals

### Goals

- **Repeatable namespace onboarding** (labels, quotas, network policies, default RBAC).
- **Least-privilege RBAC** bound to OpenShift **Groups** (or IdP claims), not long-lived user kubeconfigs in GitHub.
- **GitHub Actions** that support **batch requests** (multiple namespaces in one change) with clear inputs and audit trail.
- **Separate workflows** so you can:
  - **Provision** namespaces and base policy, and
  - **Reconcile** “already created” namespaces (for example refresh RBAC or documentation links).
- **Team isolation**: avoid a single shared admin surface and cluster-wide blast radius as the default posture.

### Non-goals (unless you explicitly expand scope)

- Replacing corporate SSO—integrate with it instead.
- Running cluster installs from this doc (only references patterns).

---

## 2. Recommended topologies (pick one deliberately)

| Topology | When to use | Tradeoffs |
|----------|-------------|-----------|
| **A. Shared cluster, strong multi-tenancy** | Cost and ops simplicity; mature platform team | Requires strict RBAC, quotas, network policy, and admission controls; higher design discipline |
| **B. Dedicated cluster per team / BU** | Strongest blast radius isolation | Highest cost and operational load |

If you must stay on **one cluster**, prefer **A** with exceptional rigor (namespaces, quotas, NetworkPolicies, and Group-based RBAC as code).

---

## 3. High-level architecture

```mermaid
flowchart TB
  subgraph GitHub["GitHub"]
    PR[Pull request: namespace manifest / request YAML]
    GA1["Workflow: provision-namespaces"]
    GA2["Workflow: reconcile-existing-namespaces"]
    OIDC["OIDC or GitHub App to OpenShift API"]
  end

  subgraph Cluster["OpenShift cluster"]
    NS[Team namespaces]
    RBAC[Group RoleBindings + optional SCC bindings]
    NP[NetworkPolicies / EgressFirewall]
    Quota[ResourceQuota / LimitRange]
  end

  PR --> GA1
  PR --> GA2
  GA1 --> OIDC
  GA2 --> OIDC
  OIDC --> NS
  OIDC --> RBAC
  GA1 --> Quota
  GA1 --> NP
```

---

## 4. Git repository layout (GitOps-friendly)

```mermaid
flowchart LR
  subgraph repos["Recommended repos"]
    R1["platform-tenancy: namespaces, quotas, base RBAC"]
    R2["team-apps: workloads and team-owned manifests"]
  end

  R1 -.-> R2
```

**Practices:**

- **`platform-tenancy`**: only cluster admins merge; contains namespace `Namespace` objects, `ResourceQuota`, `LimitRange`, `NetworkPolicy`, `RoleBinding` to **Groups**.
- **`team-apps`**: team maintains application manifests whose namespaces stay inside their allow-list; coordinate changes with `platform-tenancy` when adding namespaces.

---

## 5. Namespace request and provisioning flow

```mermaid
sequenceDiagram
  participant Dev as Developer / Team lead
  participant GH as GitHub (PR + Actions)
  participant Plat as Platform approver
  participant API as OpenShift API

  Dev->>GH: Open PR with namespaces[].yaml / request file
  GH->>GH: Validate schema, naming, labels, duplicates
  Plat->>GH: Approve + merge
  GH->>API: Apply Namespace, Quota, NP, RoleBindings
  GH->>GH: Comment PR with console / runbook links (optional)
```

**Batch / multiple namespaces:** represent them as a **list** in one file (for example `teams/acme/namespaces.yaml`) or one file per namespace under a team folder; the workflow loops with **idempotent** `kubectl apply` / OpenShift CLI.

---

## 6. OIDC users and `team-acme-admins` / `team-acme-developers` in `RoleBinding`

The manifests under `manifests/platform-tenancy/` use **`subjects[].kind: Group`** with `name: team-acme-admins` and `team-acme-developers`. That **does** support users who sign in with **OIDC**, as long as OpenShift treats them as members of those **Groups**—RBAC never lists individual OIDC emails in Git for every user.

**How it fits together**

1. A person authenticates with your **OIDC IdP**; OpenShift records a **User** (identity) for that login.
2. OpenShift must also know **which groups** that user belongs to. Typical options:
   - The IdP puts **group names** in a token claim (often `groups`), and the OpenShift **OAuth/OIDC** configuration maps or passes those through so they appear as **OpenShift Group** memberships; or
   - You run **group sync** (or another integration) that creates `Group` objects and adds users to them.
3. The **`RoleBinding`** `subjects[].name` must **exactly match** the **Group** name OpenShift uses after that mapping (for example `team-acme-admins`). If your IdP emits `acme-admins` instead, either change the IdP mapping or change the manifest names so they match.

**What not to do by default**

- Prefer **not** to bind `kind: User` to a long-lived OIDC-specific username string in Git for every employee; it churns when usernames or IdP prefixes change. **Group-based** bindings scale for OIDC-backed teams.

### Microsoft Entra ID (Azure AD)

You are **correct** in spirit: **Entra groups** must appear as **membership OpenShift can evaluate** (commonly OIDC **group claims** on the app registration plus OpenShift OAuth, and/or a **group sync** path that creates `Group` objects and users). **Access to a namespace** is granted in the cluster by a **`RoleBinding` in that namespace** whose `subjects` use `kind: Group` and a `name` that matches the OpenShift-visible group, with `roleRef` choosing `admin`, `edit`, etc. **A new team** usually means **new Entra groups** (often split admins vs developers), names **aligned** with Git, **and** new **`Namespace`** (plus quota/RBAC manifests) for that team’s environments—unless you intentionally reuse the same groups across namespaces.

#### How OpenShift connects to Microsoft Entra (OIDC) so “the same group name” works

OpenShift does **not** pull Entra groups into a namespace. It **authenticates users against Entra using OIDC**, then uses **whatever group strings OpenShift derives from that login** when it evaluates **`RoleBinding`** `subjects`.

**Does this happen automatically?** **No.** A new cluster does **not** magically see your Entra groups. Someone with **cluster-admin** (or equivalent) must **configure OpenShift OAuth** with an **OIDC IdP** and set up the **Entra app registration** (redirect URIs, credentials, optional **group claims**). If you add **group sync** or operators, those are also **explicit installs/config**, not defaults. **After** that wiring exists, **each login** can bring up-to-date membership from Entra (often via the token)—that part is “automatic” **only in the sense of every sign-in**, not “zero configuration.”

**Typical pattern (high level)**

1. **Cluster admin** configures **OpenShift OAuth** with an **OpenID Connect** identity provider aimed at your **Entra tenant** (issuer URL, client ID, secret or certificate, redirect URLs, requested scopes).
2. **Entra app registration** is set up so tokens can carry **group membership** (for example optional **ID token** / **access token** **group claims**—exact setup depends on your Azure settings and whether you emit **group display names**, **sAMAccountName-style values**, or **object IDs**).
3. When someone runs **`oc login`** or uses the **console**, OpenShift completes the **OIDC code flow**, receives tokens from Entra, and records an **identity** / **user** with **group memberships** OpenShift understands for RBAC.
4. Your Git manifest **`subjects[].name`** must **match those strings exactly** (after any mapping your cluster applies). If Entra sends **object IDs** but your YAML uses **friendly names**, they will not match until you **align Azure claims** or **change the YAML** (or add mapping in OpenShift OAuth config, depending on version and options your platform uses).

**What people mean by “sync”**

- **Lightweight:** no long-lived “sync job”—**groups appear in the token on each login** and OpenShift uses them for authorization.
- **Heavier:** a **group sync** process (or operator) creates **`Group`** custom resources on the cluster and keeps membership updated from Entra/LDAP; **`subjects[].name`** must then match those **`Group` metadata names**.

Both are valid; your platform team picks one. **OIDC OAuth to Entra is the usual front door**; whether you also materialize `Group` objects is an implementation choice.

```mermaid
sequenceDiagram
  participant User as User browser or oc
  participant OCP as OpenShift OAuth API
  participant Entra as Microsoft Entra OIDC
  User->>OCP: Start login
  OCP->>Entra: Redirect OIDC auth
  Entra-->>User: User signs in at Entra
  Entra-->>OCP: Tokens may include group claim
  OCP-->>User: OpenShift session user plus resolved groups
```

If group names in your cluster differ from the examples, update `03-rolebindings.yaml` (and keep IdP ↔ OpenShift group alignment documented in your platform runbook).

### Order for a new team (you are almost right)

You do **not** sync a group **into** a **namespace**. Namespaces do not “hold” Entra groups. You sync or map groups so **OpenShift** (login + RBAC) knows **who is in which group**; then you attach groups to a namespace using **`RoleBinding`** objects **inside** that namespace.

**Practical order**

1. **Create groups in Microsoft Entra** for the team (for example admins vs developers).
2. **Wire OpenShift to Entra** (OIDC app registration, group claims, OAuth on the cluster, and/or group sync) so that when someone logs in, OpenShift sees the **same group names** you will type in Git (`subjects[].name`). This step targets the **cluster identity layer**, not the namespace.
3. **Create the `Namespace`** (manifest + apply).
4. **Create `RoleBinding`s in that namespace** (manifest + apply) that point at those **group names** and at **`admin` / `edit`** (or your chosen `ClusterRole` names).

**Cluster apply rule:** the **`Namespace`** must exist **before** namespaced **`RoleBinding`**s can succeed. Steps 1–2 are often done **once** as platform setup; steps 3–4 repeat for each new namespace (or each new team environment).

**Say it precisely:** “**Sync in OpenShift for OIDC**” means **OpenShift can read Entra group membership at login** (OAuth/OIDC config, token claims, and/or a group sync that creates `Group` objects). That is **identity on the cluster**, not storage inside the namespace. What people casually call “**namespace mapping**” here is really **step 4**: **`RoleBinding` manifests in Git** that **list the group name** and apply **into** each namespace—`oc apply` / GitOps, not a separate “sync Entra → namespace” feature.

```mermaid
flowchart LR
  E["1 Entra groups"]
  O["2 OpenShift knows groups\nOIDC OAuth sync"]
  N["3 Namespace"]
  R["4 RoleBindings\ninside namespace"]
  E --> O
  O --> N
  N --> R
```

### Simple picture: `admin` / `edit` vs group names

In `03-rolebindings.yaml` there are **two different names** to get right:

- **`roleRef.name`** (`admin` or `edit`): picks **how powerful** the access is. It must match a **ClusterRole** that already exists on the cluster (spelling matters).
- **`subjects[].name`** (`team-acme-admins`, …): picks **who** gets that power. It must match the **group name** OpenShift uses after Microsoft Entra / OIDC (spelling matters).

```mermaid
flowchart TB
  RB[RoleBinding in one namespace]
  RB --> W["roleRef name admin or edit\nWHAT permission preset"]
  RB --> P["subject group name\nWHO gets it"]
```

If either string is wrong, you often still create the `RoleBinding`, but people will not see the access you expected.

### `admin` / `edit` vs group names: generic vs team-specific

- **`admin` and `edit` are generic permission presets** on the cluster. They are **not** “your team’s custom words”—they are **built-in `ClusterRole` names** (same names for every team). Every team **reuses** those names in `roleRef.name`.

- **Entra / OpenShift groups are a separate idea from `admin` / `edit`.** Group names are **whatever you create in Entra** and map into OpenShift. In this repo they look **per team**, for example **`team-acme-admins`** and **`team-acme-developers`**—that pattern keeps **who** is separate per team while **what** they can do still uses the shared **`admin`** / **`edit`** roles.

- **Could groups be generic?** You *could* use broad names like **`ocp-all-developers`** shared by many teams, but then **one RoleBinding grants the same people access everywhere** you reference that group—often too wide. Most designs use **team-scoped group names** and still attach **`admin` or `edit`** per namespace.

```mermaid
flowchart LR
  subgraph generic["Generic on cluster same for all teams"]
    A[ClusterRole admin]
    E[ClusterRole edit]
  end
  subgraph team["Usually per team in Entra names you choose"]
    G1[team acme admins]
    G2[team acme developers]
  end
  G1 -.->|RoleBinding roleRef| A
  G2 -.->|RoleBinding roleRef| E
```

### Reusable permissions, groups per team, and namespaces (simple)

- **Permissions (`admin`, `edit`, custom `ClusterRole`) are reusable everywhere.** They are defined **once on the cluster**. Each namespace just adds a **`RoleBinding`** that **points at the same name** (for example `edit`). You are not copying the full rule list into every namespace—only **referencing** the shared preset.

- **Groups are usually created per team in Microsoft Entra** (often at least two: people who can administer the team’s namespaces vs people who only deploy). Those names should match what you put in Git under **`subjects[].name`**.

- **How a team “maps” to a namespace:** the **`Namespace`** object does not store the group on it. You connect them by placing a **`RoleBinding` inside that namespace** that says “this **group** gets this **ClusterRole** here.” The **same group** can appear in **several namespaces** (for example dev and stage) using **one `RoleBinding` per namespace**, still reusing **`admin`** / **`edit`**.

```mermaid
flowchart TB
  CR["ClusterRoles admin edit\nshared on the whole cluster"]
  TG["Entra groups\nusually one set per team"]
  subgraph dev["Namespace dev"]
    RB1["RoleBinding\nwhich group plus which role"]
  end
  subgraph stage["Namespace stage"]
    RB2["RoleBinding\nsame idea again"]
  end
  CR --> RB1
  CR --> RB2
  TG --> RB1
  TG --> RB2
```

---
