# Collections and Relations (Database Design)

The Feedback Collection Management System stores everything in **5 collections** in MongoDB. This page shows each collection's fields, what is **embedded** inside a document, and how collections **refer** to each other. It is the MongoDB version of an ER diagram.

| Collection | What it holds |
|---|---|
| `users` | accounts: role `USER` or `ADMIN`, BCrypt password hash |
| `feedbacks` | submitted feedback, with its edit deadline and its own edit history |
| `audit_logs` | who did what and when (append-only) |
| `feedback_config` | one settings document: the edit window in minutes (default 15) |
| `revoked_tokens` | logged-out JWTs; each row is deleted automatically by a TTL index |

---

## Why each collection exists

| Collection | Its job | Without it | Written when | Read when |
|---|---|---|---|---|
| `users` | Knows **who** can log in and with which **role**. | No login, no roles, no way to say who submitted a feedback. | register; login (`lastLoginAt`); submit feedback (`feedbackCount`) | every login; submit (to copy the name) |
| `feedbacks` | The **core data**: the feedback, its `editableUntil` deadline and its edit history. | There is nothing to submit, edit or review. | submit; edit | USER's "my feedback" list; ADMIN's list of all feedback |
| `audit_logs` | A permanent record of important actions, including **rejected late edits**. | No proof that the 15-minute rule is enforced, and logins would leave no trace. | after every important action (never updated, never deleted) | investigations; showing evaluators the rule works |
| `feedback_config` | Keeps the **edit window in the database**, not hard-coded. | The 15 minutes would be fixed in Java. | first feedback submit (seeded from `EDIT_WINDOW_MINUTES`) | every submit (to compute `editableUntil`) |
| `revoked_tokens` | Makes **logout** work. A JWT stays valid until it expires, so logged-out tokens are listed here. A TTL index removes each row when the token would have expired anyway. | A logged-out token would keep working. | logout | every API call (the JWT filter checks it) |

**Why `editHistory` is not a collection of its own** but `audit_logs` is: `editHistory` is small (one entry per edit, usually 0 to 3), and always shown with its feedback, so it lives inside it. `audit_logs` covers everything (logins too), grows forever and must never change, so it gets its own collection.

---

## The diagram

**How to read it**

- A **box** is a collection (UPPER CASE) or an object embedded inside a document (lower case, e.g. `user_ref`).
- A **solid line** means **embedded**: the data is stored *inside* the parent document. No join is needed.
- A **dashed line** means **reference**: a field holds the `_id` (or another key) of a document in another collection. Reading the other side needs a second query or a `$lookup`.
- Line-end symbols are the counts: `||` exactly one, `o|` zero or one, `|{` one or more, `o{` zero or more.
- `PK` = primary key (`_id`), `FK` = holds a reference, `UK` = unique index.

To edit the diagram, paste the code below into https://mermaid.live. GitHub, IntelliJ and VS Code (with a Mermaid preview extension) also draw it directly.

```mermaid
erDiagram
    USERS {
        ObjectId _id PK
        string name
        string email UK "stored lowercase"
        string passwordHash "BCrypt, never returned"
        string role "USER, ADMIN"
        bool active
        int feedbackCount "total feedback submitted"
        date lastLoginAt
        date createdAt
        date updatedAt
        long version
    }

    FEEDBACKS {
        ObjectId _id PK
        string title
        string message
        string category "GENERAL, COURSE, FACILITY, SUPPORT, OTHER"
        int rating "1 to 5"
        object submittedBy FK "embedded user_ref"
        date submittedAt "server time, set on create"
        date editableUntil "submittedAt + editWindowMinutes (15)"
        bool edited
        date lastEditedAt
        int editCount
        array editHistory "embedded entries"
        date createdAt
        date updatedAt
        long version
    }

    user_ref {
        ObjectId userId FK "users._id"
        string name "copy of users.name"
    }

    actor_ref {
        ObjectId userId FK "users._id, null for failed login"
        string name
        string email
        string role "USER, ADMIN"
    }

    feedback_edit_entry {
        string oldTitle
        string oldMessage
        int oldRating
        object editedBy FK "embedded actor_ref"
        date editedAt "must be <= editableUntil"
    }

    AUDIT_LOGS {
        ObjectId _id PK
        string action "FEEDBACK_CREATED, FEEDBACK_EDITED, EDIT_REJECTED_EXPIRED, LOGIN_SUCCESS ..."
        object actor FK "embedded actor_ref"
        string entityType "USER, FEEDBACK, AUTH"
        string entityId "feedback id, user id or email"
        object details "free-form"
        date at
    }

    FEEDBACK_CONFIG {
        string _id PK "FEEDBACK_CONFIG"
        int editWindowMinutes "default 15, seeded from EDIT_WINDOW_MINUTES"
        object updatedBy FK "embedded actor_ref"
        date updatedAt
        long version
    }

    REVOKED_TOKENS {
        ObjectId _id PK
        string jti UK "token id"
        ObjectId userId FK "users._id"
        date revokedAt
        date expiresAt "TTL index deletes the row"
    }

    FEEDBACKS ||--|| user_ref : "1:1 · submittedBy (embedded)"
    FEEDBACKS ||--o{ feedback_edit_entry : "1:M · editHistory[] (embedded)"
    feedback_edit_entry ||--|| actor_ref : "1:1 · editedBy (embedded)"
    AUDIT_LOGS ||--|| actor_ref : "1:1 · actor (embedded)"
    FEEDBACK_CONFIG |o--o| actor_ref : "1:1 · updatedBy (embedded)"

    USERS ||..o{ user_ref : "1:M · submittedBy.userId"
    USERS |o..o{ actor_ref : "1:M · userId"
    USERS ||..o{ REVOKED_TOKENS : "1:M · userId"
    FEEDBACKS ||..o{ AUDIT_LOGS : "1:M · entityId = feedback _id"
    FEEDBACK_CONFIG ||..o{ FEEDBACKS : "1:M · editWindowMinutes applied at submit"
```

---

## Every relation, one row each

| # | Relation | Type | Field | Kind | Count |
|---|---|---|---|---|---|
| 1 | users → feedbacks (submitter) | **1:M** | `feedbacks.submittedBy` `{ userId, name }` | **extended reference** (id + a copy of the name) | a feedback has exactly 1 submitter; a user has 0..many feedbacks |
| 2 | feedbacks → edit entries | **1:M** | `feedbacks.editHistory[]` | **embedded** array | 0..many entries per feedback |
| 3 | users → edit entries | **1:M** | `editHistory[].editedBy.userId` | reference inside an embedded array | an entry has 1 user; a user has 0..many entries |
| 4 | users → audit entries | **1:M** | `audit_logs.actor.userId` | reference; `null` for failed logins | an entry has 0..1 user; a user has 0..many entries |
| 5 | feedbacks → audit entries | **1:M** | `audit_logs.entityType` + `entityId` | **polymorphic** link: `entityType` says which collection (`FEEDBACK` + feedback `_id`, `USER` + user id, `AUTH` + user id or email) | an entry points to 0..1 record; a feedback has 1..many entries |
| 6 | users → revoked tokens | **1:M** | `revoked_tokens.userId` | reference | a token belongs to 1 user; a user has 0..many tokens |
| 7 | users → settings | **1:M in the model, 1:1 in practice** | `feedback_config.updatedBy.userId` | extended reference | there is only one settings document |
| 8 | settings → feedbacks | **1:M, value copied** | `feedbacks.editableUntil` from `feedback_config.editWindowMinutes` | **value copied** at submit, no stored link | one config sets the deadline of many feedbacks |

There is **no M:M** relation in this project. A feedback has exactly one submitter, and only that submitter can edit it, so users and feedbacks are plain 1:M.

> Changing `editWindowMinutes` later does **not** move deadlines of existing feedback, because `editableUntil` was fixed when the feedback was submitted.

---

## 1:1 and 1:M in this project

| Type | Meaning | Example here | How MongoDB stores it |
|---|---|---|---|
| **1:1** | one A has one B | a feedback and its **submitter** | **embedded object** inside the feedback (`submittedBy: {...}`), no join |
| **1:M** (reference) | one A has many B | a user and the feedback they **submitted** | a **reference** on the "many" side: each feedback stores `submittedBy.userId` |
| **1:M** (embedded) | one A has a few small B, always read with A | a feedback and its **edit history** | an **embedded array** (`editHistory: [...]`) |

**Rules of thumb**

- **1:1** → embed it.
- **1:M with few "many"**, always shown with the parent → embed an array (`editHistory`).
- **1:M with many or unbounded "many"** → store a reference on the "many" side (`feedbacks.submittedBy.userId`, `audit_logs.actor.userId`).

---

## Embed or reference: why each choice

| Data | Choice | Why |
|---|---|---|
| a feedback's `editHistory` | **embed** | small, always shown with the feedback, updated together with the edit in one atomic save |
| the submitter | **extended reference** (`userId` + `name`) | the ADMIN list shows names without a join; `userId` is used for "my feedback" queries |
| audit entries | **separate collection** | they grow forever, include logins, and must never change |
| revoked tokens | **separate collection with a TTL index** | they must disappear by themselves when the token expires |
| the edit window | **`feedback_config` collection** | the 15 minutes is data, not code |

---

## How the 15-minute rule uses these fields

1. On submit, the server sets `submittedAt = now` and `editableUntil = submittedAt + editWindowMinutes`. The client never sends a time.
2. On edit, the backend loads the feedback and checks that the caller is the submitter (`submittedBy.userId`).
3. If `now > editableUntil`, it writes an `EDIT_REJECTED_EXPIRED` audit entry and returns **403**.
4. Otherwise it pushes the old values to `editHistory`, applies the change, and sets `edited`, `editCount` and `lastEditedAt`.

---

## Check the relations yourself

Run these in `mongosh` after registering a user and submitting one feedback.

**Follow a reference by hand** (two queries): a feedback, then its submitter's account.
```js
const f = db.feedbacks.findOne({}, { submittedBy: 1 })
db.users.findOne({ _id: f.submittedBy.userId }, { _id: 0, name: 1, email: 1, role: 1 })
```

**Follow it with `$lookup`** (one query, the "join"):
```js
db.feedbacks.aggregate([
  { $limit: 1 },
  { $lookup: { from: "users", localField: "submittedBy.userId", foreignField: "_id", as: "user" } },
  { $project: { _id: 0, title: 1, submitterEmail: { $first: "$user.email" } } }
])
```

**One-to-many, from the "one" side:** how many feedbacks each user submitted.
```js
db.users.aggregate([
  { $lookup: { from: "feedbacks", localField: "_id", foreignField: "submittedBy.userId", as: "items" } },
  { $project: { _id: 0, name: 1, role: 1, feedbacks: { $size: "$items" } } },
  { $sort: { feedbacks: -1 } }
])
```

**The polymorphic audit link:** the audit trail of one feedback, including rejected late edits.
```js
const id = db.feedbacks.findOne()._id.toString()
db.audit_logs.find({ entityType: "FEEDBACK", entityId: id }, { _id: 0, action: 1, "actor.email": 1, at: 1 }).sort({ at: 1 })
```

**Time rule check:** feedback whose edit window is already closed.
```js
db.feedbacks.find({ editableUntil: { $lt: new Date() } }, { title: 1, submittedAt: 1, editableUntil: 1 })
```

**Integrity check: no broken references.** Every `submittedBy.userId` must exist in `users`:
```js
db.feedbacks.aggregate([
  { $lookup: { from: "users", localField: "submittedBy.userId", foreignField: "_id", as: "u" } },
  { $match: { u: { $size: 0 } } },
  { $count: "brokenSubmitterLinks" }
])
```
No output means no broken links. MongoDB does not enforce foreign keys like SQL does, so this kind of check, and careful application code, keeps references correct.
