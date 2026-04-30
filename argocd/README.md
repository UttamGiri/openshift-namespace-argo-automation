# Argo CD: one cluster, one install, team-scoped deploys

You have **one OpenShift cluster** and **one Argo CD** (for example **OpenShift GitOps** in **`openshift-gitops`**). You **do not** install Argo CD per team. **Enforcement** is **AppProject** (allowed namespaces + repos) **plus** **Argo CD RBAC** (map **Entra / OIDC groups** to roles that can only touch that team’s `Application` set).

---

## Recommended pattern (best default)

| Layer | What it does |
|--------|----------------|
| **Single Argo CD** | One `argocd-server` / OpenShift GitOps control plane per cluster. |
| **One canonical URL** | One Route + `argocd-cm` `url` (and OIDC redirect URIs) everyone uses. |
| **SSO (OIDC)** | Same Entra app (or shared platform IdP); users sign in once. |
| **AppProject per team** | Each team gets an `AppProject` whose **`spec.destinations`** only allow **that team’s namespaces** (and allowed cluster API URL). |
| **`argocd-rbac-cm` `policy.csv`** | Map **`g, <your-openShift-group>, role:...>`** to a role that may only **`get/sync`** applications under **`team-project/*`**. |

Teams then **reuse** the same Argo CD install but **only see and sync** apps in their project and **only to namespaces** you listed on the `AppProject`.

```mermaid
flowchart TB
  subgraph cluster["One OpenShift cluster"]
    ACD["One Argo CD install openshift-gitops"]
    NS1["Example allowed namespace acme-api-dev"]
  end

  subgraph control["Access control"]
    AP["AppProject team-acme lists only that teams namespaces"]
    RBAC["argocd-rbac-cm maps OIDC groups to Argo roles"]
  end

  ACD --> AP
  ACD --> RBAC
  AP --> NS1
```

### Where groups go after SSO login (Route → Argo CD → who can do what)

1. **OpenShift `Route`** sends the browser to the **Argo CD `Service`** (same for every host that points at that service).
2. User clicks **Log in via OIDC**; Argo CD (often **Dex** or **direct OIDC** in `argocd-cm`) redirects to **Microsoft Entra**, user signs in, Entra returns **tokens**.
3. **Which claim carries “groups”** (for example the `groups` claim) is configured in **`argocd-cm`** under the **OIDC / `oidc.config`** section (exact key depends on whether you use the operator’s `spec` fields or raw YAML). That tells Argo CD **how to read group names from the token**, not yet what they are allowed to do.
4. **The actual mapping from “group name string” → “Argo CD permissions”** lives in the **`argocd-rbac-cm`** ConfigMap, key **`policy.csv`**:
   - **`g, <group-from-token>, role:<custom-role-name>`** — attach users in that OIDC group to an Argo CD role you defined.
   - **`p, role:<custom-role-name>, applications, <action>, <resource-pattern>, allow`** (and similar lines) — what that role may do (for example only `team-acme/*` applications).
5. **`AppProject`** (a separate CR) lists **allowed destination namespaces** for applications in that project. It does **not** list groups; it **limits where apps may sync**, while **`policy.csv`** limits **who** may touch which apps.

So: **Route = front door.** **OIDC + `argocd-cm` = how groups are read from the token.** **`policy.csv` = group → Argo role → allowed app/project actions.** **`AppProject` = allowed cluster destinations for those apps.**

See `examples/rbac-policy-snippet.csv` for sample `g,` / `p,` lines.

### `AppProject` and Microsoft Entra groups: is it mapped in the CSV?

**Not directly.** They work as **two layers** that meet in the **`Application`** object:

| Piece | Contains Entra / OIDC groups? | What it does |
|--------|-------------------------------|----------------|
| **`AppProject` CR** (`appproject-team-acme.yaml`) | **No.** | Names allowed **cluster/server + namespaces** (and repos, policies) for any `Application` whose **`spec.project`** is this project name (here `team-acme`). |
| **`policy.csv`** | **Yes (`g,` lines).** | **`g, team-acme-developers, role:acme-gitops-user`** — Entra-backed group → Argo CD role. **`p, role:acme-gitops-user, …, team-acme/*, allow`** — that role may only touch **applications in project `team-acme`**. |

So Entra groups are mapped **only in `policy.csv`** (plus OIDC claim config in `argocd-cm`). **`AppProject`** is the **“where may apps in project X deploy”** contract; **`policy.csv`** is the **“which groups may drive project X apps”** contract. They link because each **`Application`** has **`spec.project: team-acme`**, which must match both an **`AppProject`** name and the **`team-acme/*`** pattern in `p` lines.

### One CSV for the whole cluster, or one CSV per team?

**On the cluster there is still one `argocd-rbac-cm` → one `policy.csv` string** for that Argo CD instance. Argo CD does not load “per-team CSV files” natively.

**What companies usually do in Git:**

- **Single repo file** `policy.csv` with **all teams’** `g,` and `p,` lines (simplest for small orgs).
- **Split snippets in Git** (for example `argocd/policies/team-acme.csv`, `team-widgets.csv`) and **CI merges** them into one file before **`oc apply`** / operator patch to **`argocd-rbac-cm`** — still **one** ConfigMap on the cluster, better **change control** and reviews per team.
- **Platform team owns** the merged policy; **teams open PRs** only to their snippet.

**Rare:** totally separate Argo CD instances per team (heavy ops cost).

```mermaid
flowchart LR
  subgraph entra["Microsoft Entra"]
    G["Group team-acme-developers"]
  end
  subgraph csv["policy csv one file all teams"]
    GL["g line group to role"]
    PL["p line role to team-acme star apps"]
  end
  subgraph cr["Kubernetes CRs"]
    APPROJ["AppProject team-acme destinations"]
    APP["Application spec project team-acme"]
  end
  G -.->|OIDC token| GL
  GL --> PL
  PL -.->|may sync| APP
  APPROJ -.->|allowed namespaces| APP
```

```mermaid
flowchart LR
  RT[OpenShift Route]
  AR[Argo CD server]
  TOK[OIDC token includes groups]
  CM["argocd-cm OIDC which claim"]
  RB["argocd-rbac-cm policy csv g and p lines"]
  PJ[AppProject allowed namespaces]
  RT --> AR
  AR --> TOK
  CM -.-> TOK
  TOK --> RB
  RB -.->|who can sync what apps| AR
  PJ -.->|where apps may deploy| AR
```

---

## “Different URL per team” without a second install

**Same Argo CD process**, **extra OpenShift `Route` objects** with **different `spec.host`** values can all point at the **same** `Service` (the Argo CD / GitOps server). That gives **vanity hostnames** for bookmarks or branding.

### Do different URLs map each hostname to one team?

**No—not by themselves.** Every hostname is just another way to reach the **same** Argo CD API and UI. OpenShift **Routes** only decide **which TLS host** hits **which `Service`**; they do **not** attach a “this host means team Acme” flag that Argo CD understands.

**What actually scopes a user to a team** (any URL they use):

1. **They sign in with OIDC** (Entra). OpenShift / Argo CD knows **their identity and groups**.
2. **`argocd-rbac-cm` `policy.csv`** maps those **groups** to **Argo CD roles** that may only touch certain **`AppProject`s** or **`Application` name patterns**.
3. Each **`AppProject`** lists **allowed destination namespaces** (and repos). That stops them syncing into another team’s namespaces **even if** they could open the UI.

So: **vanity URL = optional branding / bookmark**. **Team boundary = OIDC groups + Argo RBAC + `AppProject`**, not the Route’s host header alone.

**Yes — your reading is right:** whether Argo CD is reached by **one URL or two**, **the same URL works for every team** in the sense that they all hit the **same** Argo CD. What changes per person is **not** the link they click first, but **OIDC login** (who they are, which **groups** they are in). After login, **`policy.csv`** and **`AppProject`** decide what they see and where they may sync—even on the **identical** hostname as another team.

```mermaid
flowchart LR
  A["Route host argocd-acme apps cluster"]
  B["Route host argocd shared apps cluster"]
  S["Same Service Argo CD server"]
  I["OIDC login same for both"]
  R["policy csv plus AppProject"]
  A --> S
  B --> S
  S --> I
  I --> R
```

**Caveat:** Argo CD’s **`argocd-cm` `url:`** (and OIDC **redirect / allowed origins**) normally assume **one primary external URL**. If you add many hostnames, you must align:

- **`url`** / server external URL behavior (avoid redirect loops or forced redirects to the “wrong” host for some users).
- **Entra app registration** **redirect URIs** for **every** hostname you expose, if users hit OIDC on each host.

Because of that, many platforms choose **one shared Argo CD URL** and rely on **RBAC inside the UI** so each team only sees their applications—not literally different hostnames per team.

If your requirement is **strict vanity host per team**, involve your **platform / ingress** team: either **one canonical URL + RBAC** (simplest) or **multiple Routes + coordinated `argocd-cm` and IdP redirect URI list`** (more moving parts, still one Argo CD).

---

## Relation to Kubernetes `RoleBinding` in `manifests/platform-tenancy/`

- **`RoleBinding` (OpenShift RBAC)** controls **who can call the Kubernetes/OpenShift API** (e.g. `oc apply`, console) in a namespace.
- **Argo CD RBAC + `AppProject`** controls **who can drive Argo CD** (create/sync Applications, hit which repos and which destination namespaces).

You usually align them: people in **`team-acme-developers`** get **`edit`** on `acme-*` namespaces **and** an Argo CD role that can only sync **`team-acme` AppProject** applications that target those namespaces.

---

## Files in this folder

| Path | Purpose |
|------|---------|
| `examples/appproject-team-acme.yaml` | Example `AppProject` scoping destinations to Acme namespaces. |
| `examples/rbac-policy-snippet.csv` | Example lines for `argocd-rbac-cm` `policy.csv` (merge with your cluster policy). |
| `routes/vanity-route-example.yaml` | Optional extra `Route` (same `Service`, different host)—edit hosts and service name for your cluster. |

These are **templates**; adjust **namespace**, **Service** name (`openshift-gitops-server` vs `argocd-server`), and **group names** to match your environment.
